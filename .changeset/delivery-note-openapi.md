---
'@tassyir/app': patch
'tassyir': patch
---

Re-vendor the Admin OpenAPI at backend e12e5214: products carry `deliveryNote`, the product's default note for the courier (read, and optional on create/update; `null` clears it).
