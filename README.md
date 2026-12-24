# AMERICAN SOLARS — GitHub Pages package

This package organizes the supplied AMERICAN SOLARS HTML pages for GitHub Pages.

## Files
- `index.html` — homepage (GitHub Pages entry point)
- `about.html` — About Us
- `contact.html` — contact and business inquiries
- `next-gen-solar.html` — next-generation solar modules
- `products.html` — product catalogue
- `resources.html` — resources and documentation
- `DESIGN-SYSTEM.md` — supplied brand/design reference
- `assets/product-posters/` — supplied 585W, 620W and 710W promotional graphics
- `assets/videos/` — the two supplied MP4 videos used on the homepage

## Publish with GitHub Pages
1. Sign in to GitHub and create a new repository, for example `american-solars-website`.
2. Keep the repository **Public** if using the standard free GitHub Pages option.
3. Extract this ZIP file.
4. Upload the contents of this folder (not the ZIP itself) to the repository's root.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main` and folder `/ (root)`, then Save.
8. Wait for the deployment to finish. GitHub will show the website address in the Pages section.

## Important: configure before public launch
- The supplied contact page contains placeholder business email/address details. Replace them with your real business contact information.
- The WhatsApp demo link has intentionally been disabled rather than sending visitors to a fake number. Add your actual international-format WhatsApp number.
- The contact form currently validates in the browser only. It does **not** email, save, or transmit inquiries. Connect a form backend/service before relying on it for customer leads.
- The newsletter form is also a front-end demo and does not store subscriptions.
- Product specifications, efficiency, warranty and certification claims must be checked against the actual manufacturer datasheets before publishing. The supplied pages themselves mark several specifications and documents as pending verification.
- Some product-card photos in the supplied HTML use externally hosted image URLs and therefore require an internet connection. Replace them with licensed images you own for a stable commercial website.

## Editing
Open the `.html` files in a code editor such as VS Code. Keep `index.html` at the repository root so GitHub Pages can find the homepage.
