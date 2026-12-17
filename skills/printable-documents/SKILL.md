---
name: printable-documents
description: The documents domain of webtyp — declarative printable documents (document), rendering engines (pdf, printhtml), browser printing (print), charts (chart) and QR codes (qr) — its repos, who imports whom, each one's single job and the open defects. Use before declaring a printable document, adding a rendering engine, printing PDF/HTML/images, or wiring DocumentEngines in an app.
---

# Printable documents

Map of the whole framework: [framework-map](../framework-map/SKILL.md). Last link: the code (`go doc webtyp.com/document`).

```mermaid
flowchart TD
    app[app config] -->|registers DocumentEngines once| appkit[appkit/browser]
    app --> pdffront[pdf/frontend]
    app --> printhtml
    org[organization: name, logo, footer in the DB] -->|SetLetterhead| document
    modules[domain modules] -->|describes Doc, calls d.Documents.Require| document
    modules --> view[view: BrowserDeps.Documents]
    modules --> mediaviewer[components/mediaviewer]
    appkit --> document
    appkit --> view
    view --> document
    pdffront[pdf: Engine + Worker] --> document
    printhtml[printhtml: HTML Engine with @page] --> document
    chart[chart: bar, line, pie] --> pdffront
    mediaviewer -->|PDF, Image| print[print: browser print dialog]
    document[document: Doc, Block, Engine, Catalog, conformance] --> model
    qr[qr: QR code generator]
```

| Repo | Its one job |
|---|---|
| `document` | declarative document contract (`Doc`, `Block`, `Retention`, `Paper`, `AttachmentsFolder`, `Engine`, `Catalog.Require`) and `conformance` suite; zero engines |
| `pdf` | PDF rendering engine (`pdf.NewEngine`, `pdf/frontend.NewEngine` + TinyGo `/pdf.wasm` Worker) for `FixedCopy` on `Letter`/`A4`; imperative flow API for `chart`/CLI |
| `printhtml` | HTML/SVG rendering engine (`printhtml.NewEngine`) with `@page` CSS for `PrintOnly` on `Roll80mm`, `Letter`, `A4`; one `<style>`, never `style=""`, pictures inlined as `data:` (the app CSP reaches the `blob:` frame: `mediaviewer` lifts the `<style>` out and applies it by CSSOM, `dom.Reference.FitFrame(css)`) |
| `print` | sends ready `PDF` or `Image` payloads to the browser print dialog (`blob:` iframe + `afterprint` cleanup); never imports `document` |
| `chart` | vector charts (`bar`, `line`, `pie`) drawn on `pdf` |
| `qr` | standalone QR code encoder |

## Rules

- A module declares **what** to print (`document.Doc`) and **what its domain needs** (`document.FixedCopy` or `document.PrintOnly`, plus `document.Paper`), never the engine name; it never imports `pdf` or `printhtml`.
- Each screen obtains its renderer at startup via `d.Documents.Require(keeps, paper)`: if the app forgot a matching engine in `Browser.DocumentEngines`, `appkit/browser` refuses to start.
- Every new engine must pass `document/conformance.Run` (**api-harness**).
- Pictures a document draws (photos, the logo) travel with it in `Doc.Files` (`document.DocFile{Path, Data}`); the engine stores them before drawing and the blocks reference them by `Path`. The page never writes OPFS.
- The organisation's design (logo, name, footer) is the `document.Letterhead`: data in the database, never in code. `webtyp.com/organization` (screen «Organization») stores it and its `ui` hands it to `Catalog.SetLetterhead` at startup and after each change; every renderer reads it at render time, and a screen showing a document redraws it from `Catalog.OnLetterheadChange` (the letterhead arrives after the first draw). Until a logo is uploaded it carries the app's own (`docs/logo/logo.png`, served as `image/favicon.LargestIcon`). It fills what the document leaves empty; a module never knows it.
- A record that prints a document implements `view.PrintableRecord` (`DocumentName()`, `Document(parent, photos)`; `parent` nil for the record on screen itself, the parent for a one-row child); one document per record, a document needing other data is a child entity of its own. `crudview` shows one tile per document beside the record's files and redraws it while it is edited (`Config.Documents` = `BrowserDeps.Documents`).
- The browser engine `pdf/frontend` starts `/pdf.worker.js`: `sitec` builds it in every app whose build reaches any package of the `webtyp.com/pdf` module.

## Open defects (each leaves when fixed)

- `pdf`: imperative `env.back.go`/`env.front.go` still reference `disk`/`fetch` instead of receiving `files` everywhere.
