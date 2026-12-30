# BM3Dify Premium Store — Cloudflare Pages

A static, responsive BM3Dify company website and catalogue storefront. Uses the official cream, chocolate-brown and champagne-beige identity and the supplied BM3Dify emblem.

## Included
- Premium responsive homepage and six product collections
- Product catalogue, search and sorting
- Shopping bag with quantity controls and browser persistence
- WhatsApp order handoff and custom-print enquiry
- About, contact and social links
- No build step or framework required

## Before launch
1. Open `config.js`.
2. Replace `whatsappNumber` with the BM3Dify WhatsApp number including country code and digits only (example format: `91XXXXXXXXXX`).
3. Replace the email and Instagram URL with the official BM3Dify details.
4. Review `products.js`: product names, categories, descriptions, sample prices and availability are editable. Current prices are indicative examples and must be confirmed before accepting orders.

## Deploy to Cloudflare Pages
1. Create/use the separate GitHub repository named `bm3dify`.
2. Upload the contents of this ZIP to the repository root (not the ZIP file itself).
3. In Cloudflare, create a Pages project connected to that repository and the `main` branch.
4. Framework preset: `None` / `None (static HTML)`; build command: leave blank; build output directory: `/` or `.` depending on the dashboard validation; root directory: `/`.
5. Deploy. The new Pages address should be `https://bm3dify.pages.dev` if that project name is available.

The existing `bm3dify-company-website.bm3dify.workers.dev` Worker is separate and should not be edited or deleted as part of this deployment.

## Important
This is a front-end storefront. WhatsApp is the order handoff; no online payment gateway, inventory backend, admin dashboard, customer login or Supabase integration is connected in this static version.
