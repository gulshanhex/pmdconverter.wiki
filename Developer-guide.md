# Developer guide

The JavaScript writer and native Python writer build OLE2/CFB publications with embedded JPEG artwork and TIFF preview using the same geometry and template assets. Browser/Node APIs use PDF.js; native Python uses PDFium and Pillow. The companion site owns Word rendering, UI, Studio and PWA policy.

```sh
npm ci
npm run check
npm run doctor
```

See [Python README](https://github.com/gulshanhex/pmdconverter/blob/main/python/README.md) for wheel tests, and [verification](https://github.com/gulshanhex/pmdconverter/blob/main/docs/verification.md) for platform evidence and limitations.

To refresh the local workspace, build the companion site, then run `npm run bundle:web -- ../pmdconverter-site/dist`. Test the packaged installation before publishing. Commit/push the engine first, pin the site's package and lock to its exact SHA, run clean site checks, then publish versioned releases. Never move earlier tags. Check GitHub CI and automatic Cloudflare deployment against the pushed site commit.

[Architecture](https://github.com/gulshanhex/pmdconverter/blob/main/docs/architecture.md) · [Contributing](https://github.com/gulshanhex/pmdconverter/blob/main/CONTRIBUTING.md) · [Site developers](https://github.com/gulshanhex/pmdconverter-site/wiki/Developer-guide)
