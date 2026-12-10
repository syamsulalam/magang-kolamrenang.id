# Index Fix Report

- Mode: apply
- Fixes: canonical, noindex, title, meta_description, images_alt, schema, sitemap
- Files scanned: 5
- Files changed: 5

## Changes by fix

| Fix | Changes |
|---|---:|
| canonical | 5 |
| meta_description | 4 |
| schema | 5 |
| title | 5 |

## Self-verification (audit before vs after)

| Verdict | Before | After |
|---|---:|---:|
| WORTHY | 1 | 3 |
| FIX-FIRST | 1 | 2 |
| NOT-INDEXABLE | 3 | 0 |
| Regressions | - | 0 |

## Per-file (first 200)

| File | Changes |
|---|---|
| `404/index.html` | canonical inserted -> https://magang-kolamrenang.id/404/, title: 'Page not found - Kolam Renang Indonesia' -> 'Page not found - Kolam Renang Indone - magang-kolamrenang.id', meta description inserted  |
| `category/uncategorized/index.html` | canonical inserted -> https://magang-kolamrenang.id/category/uncategorized/, title: 'Uncategorized - Kolam Renang Indonesia' -> 'Uncategorized - Kolam Renang Indones - magang-kolamrenang.id', meta des |
| `feed/index.html` | canonical inserted -> https://magang-kolamrenang.id/feed/, title: 'Redirecting...' -> 'Redirecting... - magang-kolamrenang.id', BreadcrumbList JSON-LD injected |
| `hello-world/index.html` | canonical -> https://magang-kolamrenang.id/hello-world/, title: 'Hello world! - Kolam Renang Indonesia' -> 'Hello world! - Kolam Renang Indonesi - magang-kolamrenang.id', meta description inserted (85 |
| `index.html` | canonical -> https://magang-kolamrenang.id/, title: 'Kolam Renang Indonesia' -> 'Kolam Renang Indonesia - magang-kolamrenang.id', meta description inserted (113), BreadcrumbList JSON-LD injected |
