# Archive-to-Tree URL Transformer
** Used this tool for that bloody Qualcomm useless Licensing tool job.**
A small React web tool for converting archive URLs into tree-view URLs. It replaces `/archive/` with `/tree/` and removes a trailing `.tar.gz` extension.

## Use

Paste a valid URL and choose **Process Current**, or use **Paste & Process** to read it from the clipboard. The transformed URL is copied to the clipboard and opened in a new tab. The last 10 transformations are kept in the current browser session.

## Run locally

```bash
npm install
npm run dev
```

Build for production with `npm run build`.

> NOTE: Check netlify for temp deployment state.

> This tool is useless generally.
