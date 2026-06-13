# Regent Arc Learning Center

This directory contains the public-safe static learning center for Regent Arc and Strix.

## Local preview

```bash
python3 -m http.server 8088 --directory docs-site
```

Open `http://127.0.0.1:8088`.

## GitHub Pages target

Expected public URL after GitHub Pages is enabled on the public docs repository:

`https://wcoreiron-rgb.github.io/regentarc-learning/`

## Publishing note

Do not add customer data, tenant identifiers, raw prompts, uploaded files, credentials, secrets, or AI telemetry.

The private product repository keeps this source for portal deployment. The public docs-only mirror owns GitHub Pages publishing.
