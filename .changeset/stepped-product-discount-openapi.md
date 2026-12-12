---
'@tassyir/app': minor
'@tassyir/dev-mcp': patch
'create-tassyir-app': patch
---

Re-vendor the Admin OpenAPI at backend 65caa015: a product discount carries `everyPieces` (fixed amount only: the discount is taken once per that many pieces of the covered products, counted together; `null` = off each piece), and the product write routes can answer 409 `PRODUCT_SKU_NEEDS_STOCK_LINK`. The offers guides describe the step, and the error page for the new code is added.
