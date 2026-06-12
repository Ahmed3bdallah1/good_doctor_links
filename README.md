# Good Doctor Center — Legal & Support Pages

Static webpages for the **Good Doctor Center** app, styled to match the app theme.

## Pages

| Page | English | Arabic |
|------|---------|--------|
| Home | [index.html](index.html) | — |
| Privacy Policy | [privacy_policy.html](privacy_policy.html) | [privacy_policy_ar.html](privacy_policy_ar.html) |
| Contact Us | [contact_us.html](contact_us.html) | [contact_us_ar.html](contact_us_ar.html) |

## Structure

```
gdc-legal-pages/
├── index.html
├── privacy_policy.html
├── privacy_policy_ar.html
├── contact_us.html
├── contact_us_ar.html
├── favicon.png
├── css/
│   └── legal.css
├── icons/
│   ├── Icon-192.png
│   └── Icon-512.png
└── README.md
```

## Local preview

Open any `.html` file in a browser, or serve the folder:

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

Then visit `http://localhost:8080`

## Deploy to GitHub Pages

1. Create a new repository (e.g. `gdc-legal-pages`)
2. Copy this folder's contents into the repo root
3. Push to GitHub
4. Go to **Settings → Pages → Source** and select the `main` branch
5. Your pages will be available at:
   - `https://<username>.github.io/gdc-legal-pages/`
   - `https://<username>.github.io/gdc-legal-pages/privacy_policy.html`
   - `https://<username>.github.io/gdc-legal-pages/contact_us.html`

## Use in the app

Update your app URLs to point to the hosted pages, for example:

```
Privacy Policy: https://<username>.github.io/gdc-legal-pages/privacy_policy.html
Contact Us:     https://<username>.github.io/gdc-legal-pages/contact_us.html
```

## Contact

- Support: support@gooddoctorcenter.com
- Privacy: info@tajadud.org
- Developer: [tajadud.org](https://tajadud.org)
