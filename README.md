# TSOY SEO Desk

Web app for the SEO + GEO workflow of The School of You (theschoolofyou.in). It is a static page and stores nothing.
It reads and writes a private data repo (`tsoy-seo-desk-data`) through the GitHub API with a fine-grained token that stays
in the browser. A GitHub Action in the data repo runs Claude and commits the results back.

Open https://anandmenongrowth.github.io/tsoy-seo-desk/ , connect once (repo `anandmenongrowth/tsoy-seo-desk-data` plus a
token with Contents read and write on that repo only).
