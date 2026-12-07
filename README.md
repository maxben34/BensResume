# Ben Kaplan's public resume

Static resume page for https://bensresu.me. No build step or dependencies.

## Preview locally

From this repository's root:

```sh
python3 -m http.server 8001
```

Open http://localhost:8001. Verify the embedded PDF and the direct-open and download links. Some mobile browsers prefer opening the PDF directly.

## Updating the resume

Replace `Ben_Kaplan_Resume.pdf` with the current Core resume. Keep the stable filename and copy the identical PDF to the portfolio repository. Update the date in `index.html`.

The current PDF is the December 4, 2026 Core resume. Historical PDFs remain untouched, but the public landing page no longer points to them.

## Hosting

GitHub Pages is verified to serve this repository from the `master` branch, repository root (checked December 7, 2026). Preserve the existing `CNAME` and icons. `.nojekyll` keeps serving static files directly. No deployment has been performed as part of this local refresh.

The landing page displays a rendered preview rather than requiring an embedded PDF viewer. Keep `resume-preview.png` and `Ben_Kaplan_Resume.txt` synchronized with the PDF. The Open and Download links retain the original, selectable-text PDF.
