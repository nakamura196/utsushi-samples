# utsushi-samples

Sample data for **Utsushi**, a TEI/XML transcription editor over IIIF images (https://tei-editor.ldas.jp/). One repository, one folder per editing mode:

```
ocr/       OCR editor                    one TEI file per page image (4 files, 91 lines)
books/     OCR editor with a book list   one TEI file per book (3 books, 3 pages each)
genetic/   genetic editor                books of pages, signs in layers (2 books, 5 pages)
LICENSE
```

Utsushi picks the editor from the nearest `.tei-editor.json`, looking from the opened file's folder up to the repository root. No file at all means the OCR editor. That is why `ocr/` has no config file, while `books/` and `genetic/` each have their own.

## Open it in Utsushi

- Without signing in (read-only trial, nothing is saved): https://tei-editor.ldas.jp/en/github?owner=nakamura196&repo=utsushi-samples
- Signed in with GitHub: open https://tei-editor.ldas.jp/en/github, choose this repository, and (on your own copy) save back to GitHub.

## Use this template

This repository is meant to be a GitHub template: click **Use this template** to get a copy with its own history, then open your copy in Utsushi and sign in to edit and save it. You get all three modes; delete the folders you do not need.

## ocr/: the OCR editor

Pick a TEI file to see the page image beside the lines, and correct the text line by line. Each line (`lb`) points to its zone in `facsimile` by `corresp`. The zone holds the line's rectangle, in the pixels of the full-resolution IIIF canvas. Each file has `facsimile/@sameAs` (the IIIF manifest), `surface/@sameAs` (the canvas) and the image URL in `graphic`.

## books/: a book list for the OCR editor

`books/.tei-editor.json`:

```json
{"mode":"ocr","books":{"layout":"file-per-book","dir":"docs"}}
```

Each book is one multi-page TEI file in `books/docs/`. Paths in a config file are relative to the folder that holds it, so `dir` means `books/docs`. The list reads a small index (`books/books-index.json`) instead of opening every file. The status of a book is `revisionDesc/@status` in its file: `todo`, `in-progress`, `done`, or absent (not set). Who changed it and when is recorded in `change[@type="status"]`.

| Book | Status |
| --- | --- |
| `docs/rongo-vol1.xml` | not set |
| `docs/saiou-uma.xml` | in-progress |
| `docs/kameya-urashima.xml` | done |

After changing book files outside the editor, rebuild the index from a full checkout. Use the script in the Utsushi repository: `pnpm books-index <checkout> --folder books` in `apps/editor` (add `--check` to only test that it is up to date). Then commit the index.

## genetic/: the genetic editor

`genetic/.tei-editor.json`:

```json
{"mode":"genetic","profile":"ge-v1"}
```

The genetic editor describes a page as layers (writing stages). Each layer holds signs: a zone on the image plus its text. Pages are grouped in books: every folder under `genetic/` with a `book.json` is a book, and `book.json` lists its pages in order. Each page has a status. A page is opened for editing only if the editor can write it back unchanged; the pages here were checked that way.

```
genetic/bakin-letters/   book.json, f005.xml, f006.xml, f007.xml   (3 pages)
genetic/saiou-uma/       book.json, f004.xml, f005.xml             (2 pages)
```

Each page has two layers, "Main text" and "Short lines", and a few notes. The signs are NDL Koten OCR lines, one sign per line (17 + 28 + 28 and 47 + 74 in the five pages). **The split into layers is mechanical**: lines shorter than 60% of the page's median line height go to "Short lines". It only demonstrates the structure; it is not a palaeographic judgement about writing stages. The notes mark the two lowest-confidence lines of each page. Page statuses: bakin-letters f005 done, f006 in-progress, f007 not set; saiou-uma f004 in-progress, f005 not set. A page with no status is shown as in progress when it already has signs (as every page here does), and as to do when it is empty.

The status history in `books/` and `genetic/` uses the placeholder account `utsushi-sample`.

## Image sources and terms

All page images are loaded from the National Diet Library (NDL) Digital Collections through IIIF; no image is stored in this repository. Checked on 2026-12-04.

- 論語 10卷 一 (Rongo / Analects, 10 vols., vol. 1), Edo period woodblock print, call number わ123-20
  - PID `info:ndljp/pid/11892692`, https://dl.ndl.go.jp/pid/11892692, DOI 10.11501/11892692
  - Manifest: https://dl.ndl.go.jp/api/iiif/11892692/manifest.json
  - Pages used: images 4 to 7 (`ocr/`), images 4 to 6 (`books/`)
- 人間万事賽翁馬 3巻 (Ningen banji saiō ga uma, vol. 3), Kyokutei Bakin, Kansei 12 [1800], call number 207-1741
  - PID `info:ndljp/pid/10301438`, https://dl.ndl.go.jp/pid/10301438, DOI 10.11501/10301438
  - Manifest: https://dl.ndl.go.jp/api/iiif/10301438/manifest.json
  - Pages used: images 4 to 6 (`books/`), images 4 and 5 (`genetic/`)
- 亀屋万年浦島栄 2巻 (Kameya mannen Urashima no sakae, vol. 2), Fukagawa Kinrin, Tenmei 3 [1783], call number 208-511
  - PID `info:ndljp/pid/8929445`, https://dl.ndl.go.jp/pid/8929445, DOI 10.11501/8929445
  - Manifest: https://dl.ndl.go.jp/api/iiif/8929445/manifest.json
  - Pages used: images 4 to 6 (`books/`)
- 曲亭馬琴手簡 [1] (Letters of Kyokutei Bakin [1]), handwritten, [Tenpō era], call number WA25-28
  - PID `info:ndljp/pid/2585164`, https://dl.ndl.go.jp/pid/2585164, DOI 10.11501/2585164
  - Manifest: https://dl.ndl.go.jp/api/iiif/2585164/manifest.json
  - Pages used: images 5 to 7 (`genetic/`; handwritten, so the OCR text is very unreliable)

Terms: all items above show, on their NDL pages, 公開範囲 "ログインなしで閲覧可能" and "インターネット公開（保護期間満了）" (viewable without login; internet publication, protection period expired), and the IIIF manifests give Access Restrictions "PDM" (public domain mark). Please read NDL's own notes on reuse of such content before redistributing the images: https://dl.ndl.go.jp/

## License

The transcriptions and the TEI markup (everything in this repository) are licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (see `LICENSE`). The page images are not part of this repository and stay under the terms of the National Diet Library (see above).

The line text is the unedited output of NDL Koten OCR-Lite (https://github.com/ndl-lab/ndlkotenocr-lite, CC BY 4.0), with one change: detections made only of the placeholder character □ were dropped. Expect recognition errors; the text is a starting point for editing, not a reliable transcription.
