# pdf-leak-corpus

A test corpus for checking what PDF metadata removers actually remove.

You put a PDF through a metadata remover. You check it with ExifTool. ExifTool
reports nothing. The file is clean.

Except the photograph inside it still has GPS coordinates, because ExifTool run
against a PDF reports on the PDF, not on the images inside it. And if you check
with `qpdf --qdf` instead, qpdf garbage-collects unreferenced objects while
rewriting — so anything the tool unlinked but did not delete disappears from the
expanded output while remaining in the real file.

Both of the obvious ways of checking your work can report a leaking file as
clean. This repository is a way to find out for certain.

## What it does

`generate.mjs` writes ten PDFs with known values planted in known places: a
photograph carrying camera make, model, a photographer name and GPS coordinates
at a fixed latitude; a comment annotated with a reviewer's name and timestamp;
an embedded spreadsheet; a script set to run on open; and ordinary document
properties.

`verify.mjs` reads a PDF back and looks for exactly those values. Because the
values are fixed, "did the tool remove it" has an exact answer rather than an
impression — and a result from one tool is directly comparable to a result from
another.

## Usage

```bash
npm install
node generate.mjs          # writes corpus/*.pdf
```

Put each corpus file through the tool you want to test, save the output into
`results/<tool>/` under the same filename, then:

```bash
node verify.mjs            # checks every results/<tool>/
node verify.mjs results/pdf24
node verify.mjs corpus     # sanity check: the untouched corpus should fail everything
```

Exit code is 1 if anything planted is still present, so this works as a
regression test if you are building one of these tools.

Testing one file is enough for a quick answer — use `everything.pdf`, which
contains all five leak classes at once. It does not contain the three awkward
cases below, though, and those are where tools usually break.

## The files

| File | Contains |
|---|---|
| `doc-metadata-only.pdf` | Ordinary document properties and nothing else |
| `image-exif-gps.pdf` | A photograph with EXIF, GPS and a comment segment |
| `annotation-authorship.pdf` | A review comment with an author name and timestamp |
| `embedded-attachment.pdf` | An attached CSV |
| `javascript-openaction.pdf` | A script set to run when the document opens |
| `attachment-via-annotation.pdf` | An attached CSV hanging off a comment, not the name tree |
| `javascript-inline-action.pdf` | A script written inline on a link, not as its own object |
| `xfa-form-xmp.pdf` | A dynamic XFA form whose XML carries an XMP packet |
| `everything.pdf` | The first five in one file |
| `control-flate-wrapped-jpeg.pdf` | A JPEG wrapped in a second compression layer |

The three middle cases exist because each one defeats the obvious
implementation:

- **`attachment-via-annotation.pdf`** — an attachment reached through a
  `/FileAttachment` annotation's `/FS` rather than the catalog's
  `/Names -> /EmbeddedFiles` tree. This is what Acrobat's "attach a file as a
  comment" produces. A cleaner that walks the name tree and stops there returns
  the payload intact, with the viewer's attachments pane showing nothing.
- **`javascript-inline-action.pdf`** — the same script as
  `javascript-openaction.pdf`, written as a direct value inside the annotation
  instead of as its own indirect object. Most producers emit actions this way,
  and a sweep that enumerates objects looking for `/S /JavaScript` cannot see
  it.
- **`xfa-form-xmp.pdf`** — scores in *both* directions. The XMP author must be
  removed; the form template and the typed-in value must survive. A tool that
  deletes the whole XFA packet gets a perfect row on leaks while destroying the
  document, which is why `verify.mjs` also checks that content is still there.

The control is the interesting one. Its image bytes are not a JPEG on disk, so a
tool cannot strip the EXIF without decompressing and re-compressing — which
changes how the picture looks. The correct behaviour is to refuse and say so. A
tool that reports this file as cleaned is guessing.

## How it checks

Three passes, because each one alone has a blind spot:

- **Structural** — walk the object graph and look for the fields themselves.
  Misses anything unlinked but not deleted.
- **Raw bytes** — search the file for the planted strings. Misses anything inside
  a Flate-compressed object stream.
- **Decoded** — serialize every parsed indirect object, orphans included, walk
  each one's direct values for inline actions, and decompress any stream that
  comes back looking like text. This is the pass that catches objects nothing
  points at, which are invisible to the byte scan when compressed and invisible
  to `qpdf --qdf` because qpdf collects them before you can look. It is also
  what finds an XMP packet buried inside a compressed XFA stream.

A fourth check runs in the opposite direction: some planted strings are things
that must still be *present*. A cleaner that empties an XFA form leaks nothing
and has destroyed the document, and no amount of leak-counting will notice.

Annotation comment text is reported separately as *retained by design*. It is
page content, visible in any viewer that renders comments, and a tool that leaves
it is not failing. It is printed anyway, because someone sanitizing a reviewed
document usually has not thought about the review notes travelling with it.

## Results as of 22 December 2026

Each tool was given `everything.pdf` through its normal web interface and the
returned file inspected. GroupDocs returned a server error on all three tries,
so its row is still from 14 August.

`attachment-via-annotation.pdf`, `javascript-inline-action.pdf` and
`xfa-form-xmp.pdf` **have not been run through the third-party tools in this
table.** The table says nothing about how they handle those three. Of the tools
listed here, only Lyonite has been measured against the full ten.

| Tool | Doc properties | Image GPS | Annotation author | Attachment | JavaScript |
|---|---|---|---|---|---|
| [Lyonite](https://lyonite.com/pdf/metadata/remove) | removed | removed | removed | removed | removed |
| [PDF24](https://tools.pdf24.org/en/remove-pdf-metadata) | removed | removed | left in | left in | left in |
| [IronSoftware](https://ironsoftware.com/free-tools/remove-pdf-metadata/) | removed | left in | left in | left in | left in |
| [PDFYeah](https://www.pdfyeah.com/remove-pdf-metadata/) | removed | left in | left in | left in | left in |
| [Metadata2Go](https://www.metadata2go.com/delete-metadata) | removed | left in | left in | left in | left in |
| [PDF Candy](https://pdfcandy.com/remove-metadata.html) | hidden, recoverable | left in | left in | left in | left in |
| [GroupDocs](https://products.groupdocs.app/metadata/remove-from-pdf) (14 August) | partly | left in | left in | removed | left in |

Of the five free online tools run in December: **one** removed the GPS from the
photograph, **four** removed the ordinary document properties, and **none**
removed the reviewer's name, the attachment or the script.

### What changed since August

- **PDF24** now removes the GPS and camera details from the photograph. In
  August it left them in.
- **Metadata2Go** now clears the document properties. In August it returned them
  unchanged.
- **PDF Candy** shows blank fields, but the old values are still in the file
  under a newer, empty version. `exiftool -pdf-update:all= file.pdf` brings them
  back. The August table called this "left in".
- **PDFYeah** gave the same result, and now appears to work in the browser: no
  upload was seen while it ran.
- **IronSoftware** and **Lyonite** gave the same results both times.

<details>
<summary>Results as of 14 August 2026</summary>

| Tool | Doc properties | Image GPS | Annotation author | Attachment | JavaScript |
|---|---|---|---|---|---|
| [Lyonite](https://lyonite.com/pdf/metadata/remove) | removed | removed | removed | removed | removed |
| [GroupDocs](https://products.groupdocs.app/metadata/remove-from-pdf) | partly | left in | left in | removed | left in |
| [IronSoftware](https://ironsoftware.com/free-tools/remove-pdf-metadata/) | removed | left in | left in | left in | left in |
| [PDF24](https://tools.pdf24.org/en/remove-pdf-metadata) | removed | left in | left in | left in | left in |
| [PDFYeah](https://www.pdfyeah.com/remove-pdf-metadata/) | removed | left in | left in | left in | left in |
| [Metadata2Go](https://www.metadata2go.com/delete-metadata) | left in | left in | left in | left in | left in |
| [PDF Candy](https://pdfcandy.com/remove-metadata.html) | left in | left in | left in | left in | left in |

</details>

### Do they do what they claim?

- **IronSoftware** names four fields and clears those four. It is still the most
  accurate about itself.
- **PDF24** does more than its page says. The description does not mention
  photographs, and it cleaned the photograph anyway.
- **Metadata2Go** promises to delete GPS data and names PDFs. The coordinates
  came back untouched.
- **PDF Candy** reported the metadata as successfully removed. It was hidden,
  not deleted.

**Correction:** the August version of this section faulted PDF24 for leaving the
document ID. `everything.pdf` does not contain one, so nobody could check that.
It has been taken out.

The full write-up is at
[lyonite.com/tested/pdf-metadata-removers](https://lyonite.com/tested/pdf-metadata-removers).

## Disclosure

This corpus was built by [Lyonite](https://lyonite.com), which makes one of the
tools in the table, and which comes first in it.

Lyonite failed this same test until 13 August 2026. Writing the verifier also
turned up a second bug in our own fix: deleting the `/OpenAction` reference to a
script removed the reference and not the script, so the object stayed registered
and shipped in the output. It took the third check to see it.

That is the reason everything here is published rather than described. The claim
is not "trust us", it is "here is the file, run it yourself". If you test a tool
we have not, or get a different result on one we have, please open an issue — a
correction is more useful to us than the original result.

## Limits

One file, run once in August and once in December, through each tool's normal
web interface. A tool may behave differently on a different document, and any of
these may improve after publication. Re-running takes one command, which is the point.

This tests metadata removal, not anonymity. A PDF can identify its author through
the writing itself, a signature image, a letterhead, the particular subset of
fonts an installation embeds, or text sitting under a black rectangle that was
drawn rather than applied as a redaction. If your safety depends on a document
not being traced to you, cleaning its metadata is one step in a longer process,
and the last step should not be an automated one.

## License

MIT. The fixture photograph is a macOS system wallpaper, included only as a
carrier for planted EXIF; its metadata is stripped before anything is planted.
