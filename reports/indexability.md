# Indexability Audit

- Site: `https://magang-kolamrenang.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 5 |
| WORTHY | 1 |
| FIX-FIRST | 1 |
| NOT-INDEXABLE | 3 |
| Hard failures | 3 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/404/` | 48 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data, soft_404 |
| `/category/uncategorized/` | 62 | NOT-INDEXABLE | canonical, sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/feed/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/hello-world/` | 71 | FIX-FIRST | sitemap, click_depth, word_count, title, meta_description, structured_data |
