# Invizia static website (Cloudflare Pages-ready)

This is a static export of the public-facing Invizia page from the supplied Odoo module. It preserves the page sections and the existing Invizia CSS.

## Deploy on Cloudflare Pages (free plan)

1. Create a GitHub repository, for example `invizia-website`.
2. Upload `index.html` and the `assets/` folder to the repository root.
3. In Cloudflare Dashboard, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
4. Select the GitHub repository. Choose **None** for framework preset.
5. Leave Build command empty. Set Build output directory to `/` (or `.` if the UI requests a relative directory).
6. Deploy. Cloudflare will provide a `*.pages.dev` URL.

## Important before publishing

- The original Odoo contact CTA points to `/contactus`. That Odoo route is not included in this static export. Replace the `href="/contactus"` in `index.html` with your real contact URL, email link, or a form endpoint before launch.
- This export is a public marketing page only. Odoo-dependent login, CRM, live campaign data, WhatsApp sending, and server-side features are not included.
- Bootstrap 5.3.3 and Google Fonts are loaded from their public CDNs. The page needs internet access for those assets.
- Your original Odoo ZIP and local project have not been modified.
