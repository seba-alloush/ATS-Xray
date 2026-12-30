# ATS X-Ray

A bilingual (English / Arabic) client-side ATS resume simulator with a dark, responsive X-Ray interface.

## Features

- Resume text input or local PDF/TXT upload (PDF text extraction via PDF.js).
- English and Arabic interface with RTL layout.
- Sample resume and job description for a quick demo.
- Keyword comparison with matched and missing terms.
- Educational alignment score and document-format diagnostics.
- Truthful, editable bullet-point improvement prompts.
- Export scan results as TXT or HTML.
- No backend, account, or resume upload: analysis runs in the browser. The PDF parser and worker are bundled locally.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static file server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes

- PDF.js 3.11.174 and its matching worker are vendored under `vendor/pdfjs-3.11.174/`; PDF text extraction does not require a CDN or network access.
- The bundled PDF.js distribution is licensed under Apache-2.0; see `vendor/pdfjs-3.11.174/LICENSE`.
- On HTTPS or localhost, a service worker caches the app shell and PDF.js files after the first successful load so the app can reopen offline. Service workers are not available when opening the HTML directly via `file://`.
- Scoring is a heuristic educational estimate, not a prediction of any employer's ATS result.
- Review every suggested edit and only include skills, experience, and metrics that are accurate.
