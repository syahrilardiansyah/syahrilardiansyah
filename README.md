### Syahril Ramadhani Ardiansyah

I delete manual steps. Most of them are in warehouse ops.

| The step nobody wants | What replaced it |
|---|---|
| Reading SKU PDFs and retyping the recap | [Scane-SKU-Form-PDF](https://github.com/syahrilardiansyah/Scane-SKU-Form-PDF), a Python app that reads the PDF, splits bundles, and exports Excel. Windows build, OCR fallback included. |
| Looking up 200+ return packages in BigSeller, one by one | A Google Apps Script that imports xlsx/csv/zip, dedupes with resi + SKU as the key, then fills product, qty and order date into each brand tab. |
| Counting stock per brand by hand | An internal stock dashboard: Bun + React, Go/Echo, PostgreSQL, Docker. |

How the return matcher runs:

```mermaid
flowchart LR
  A[BigSeller export] --> B[read xlsx / csv / zip]
  B --> C[dedupe by resi + SKU]
  C --> D[fill product, qty, date]
  D --> E[price set separately]
```

Stack: Laravel, React, TypeScript, Python, Go, PostgreSQL, MySQL, Docker. Open to web development work.
