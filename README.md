<div align="center">

![QR Generator animated neo-brutalist banner](assets/qr-animated.svg)

# QR Generator

**Make it. Scan it. Own it.**

A free, open-source QR code maker that runs entirely in your browser — no account, no tracking, no redirects, and no QR expiry.

[![GitHub repo](https://img.shields.io/badge/GitHub-mohamed--Mma%2FQR--Generator-111111?style=for-the-badge&logo=github)](https://github.com/mohamed-Mma/QR-Generator)
[![Apache 2.0](https://img.shields.io/badge/Project%20license-Apache--2.0-f7ff00?style=for-the-badge&labelColor=111111)](LICENSE)
[![Third-party MIT](https://img.shields.io/badge/QR%20engine-MIT-ff4ecd?style=for-the-badge&labelColor=111111)](LICENSES/MIT-third-party.txt)
[![No build step](https://img.shields.io/badge/Build-none-ffffff?style=for-the-badge&labelColor=111111)](#-run-locally)

</div>

---

## ✳ What it does

Create static QR codes for:

- Websites and landing pages
- Wi-Fi networks
- WhatsApp chats
- Contact cards (vCard)
- Email, SMS, phone calls, and plain text
- Social profiles and map locations
- Calendar events, Skype, and Zoom
- PayPal and Bitcoin payment requests
- PDF, image, and video links

### Export and customize

- Download **PNG, JPG, or SVG**
- Pick QR size and error-correction level
- Customize foreground/background colors and gradients
- Choose square, rounded, or dot modules
- Add an optional logo and caption
- Share the generated PNG where browser sharing is supported

## ◈ Privacy by design

QR payloads are encoded locally by JavaScript in your browser. The generator does not upload the content to a QR service, and it has no account system, analytics, or tracking code.

A static QR code contains its destination directly in the image. It does not rely on a subscription, a redirect service, or this repository staying online.

> **Important:** If a QR code points to a URL, that destination can still change or go offline. The QR image itself does not expire, but the linked website or service remains outside this project's control.

## ▣ Preview

![QR Generator app screenshot](assets/screenshot.png)

## ⚡ Run locally

No package manager, dependencies, or build process required.

```bash
git clone https://github.com/mohamed-Mma/QR-Generator.git
cd QR-Generator

# Python
python -m http.server 8080

# Then open http://localhost:8080
```

You can also open `index.html` directly in a modern browser. A local HTTP server is recommended for a hosting-like environment.

## 🚀 Deploy

This is a static website. Upload the repository contents to the document root of any static host (GitHub Pages, Netlify, Cloudflare Pages, or ordinary web hosting).

For GitHub Pages:
1. Open **Settings → Pages** in the repository.
2. Select **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then save.
4. Wait for the Pages deployment workflow to finish.

The site links and manifest are configured for the GitHub Pages project path `/QR-Generator/`. If you deploy to a domain root instead, remove that prefix from root-relative links and set `start_url` back to `/` in `site.webmanifest`.

## 🧪 Validate before publishing

```bash
python tests/validate_site.py
node --check app.js
```

The structural validator checks HTML titles/headings, JSON-LD, canonical URLs, sitemap consistency, local references, and the client-side privacy boundary.

## 🗂 Project structure

```text
QR-Generator/
├── index.html
├── app.js
├── qrcode-matrix.js
├── styles.css
├── assets/
│   ├── favicon.svg
│   ├── qr-animated.svg
│   └── demo / screenshots
├── LICENSE
├── LICENSES/
│   ├── Apache-2.0.txt
│   └── MIT-third-party.txt
├── THIRD_PARTY_NOTICES.md
├── SECURITY.md
├── CONTRIBUTING.md
└── tests/
    └── validate_site.py
```

## ⚖ Licenses & required notices

This repository intentionally does **not** add unrelated or conflicting licenses. Each component keeps the license that actually applies to it:

| Component | License | Notice |
|---|---|---|
| QR Generator project files | Apache License 2.0 | [`LICENSE`](LICENSE) |
| Vendored QR encoding engine (`qrcode-matrix.js`) | MIT | [`LICENSES/MIT-third-party.txt`](LICENSES/MIT-third-party.txt) |
| Third-party attribution summary | — | [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |

When redistributing, keep the applicable copyright and license notices. Apache-2.0 also requires preservation of relevant NOTICE attributions when one is supplied. The MIT notice must accompany copies or substantial portions of the vendored encoder. See the full license texts for the exact terms.

**Trademark note:** “QR Code” is a registered trademark of DENSO WAVE INCORPORATED. This project is an independent QR-code utility and is not affiliated with or endorsed by DENSO WAVE.

## 🤝 Contributing

Bug reports and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the security reporting guidance in [SECURITY.md](SECURITY.md).

---

<div align="center">

**Built for the open web. No strings attached.**

[Open an issue](https://github.com/mohamed-Mma/QR-Generator/issues) · [Browse the source](https://github.com/mohamed-Mma/QR-Generator)

</div>
