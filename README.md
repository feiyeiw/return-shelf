# Commerce Shelf

An independent Shopify tool directory with five topics. The returns listings are in [directory.mjs](directory.mjs). The topic descriptions and other app listings are in [shopify.mjs](shopify.mjs). Each app page links to its Shopify source and official website. Each Commerce Shelf setup service counts as one entry in its topic.

- [Commerce Shelf website](https://commerceshelf.com/)
- [Print Shopify packing slips and download the free Liquid template](https://commerceshelf.com/guides/print-shopify-packing-slips/#free-packing-slip-template)
- [Add a branded order tracking page to Shopify](https://commerceshelf.com/guides/shopify-branded-order-tracking-page/)

## Build and deploy

Requires Node.js 22 or later.

```sh
npm ci
npm run build
npm run dev
```

The static build writes `dist/`. Cloudflare Pages runs the subscription endpoint from `functions/`. Deploy the checked-out main branch to the existing Direct Upload project with `npm run deploy`. Set `CLOUDFLARE_ACCOUNT_ID` and a Pages-scoped `CLOUDFLARE_API_TOKEN` in your deployment environment. Deployment does not require Vercel.

## Subscription

Create a dedicated segment in Resend. In the Cloudflare Pages production environment, set `RESEND_API_KEY` as an encrypted secret using a key with Contacts access, and set `RESEND_SEGMENT_ID` to the corresponding segment ID. Deploy again if Cloudflare prompts for a new deployment. For local testing use `.dev.vars`, which is ignored by Git.

The form sends only the submitted email to the server-side Resend Contacts API. It displays an unavailable message until configuration is present and reports success only after the provider accepts the request.

## Sponsorship

By default, the sponsor page accepts applications through a public GitHub issue template or by email. To activate checkout after approving an offer, supply a live Stripe Payment Link in `STRIPE_PAYMENT_LINK` at build time, then redeploy. With checkout active, the sponsor page shows the Stripe button and places the GitHub link in the application details. No Stripe API key is required. Approved listings can be marked as sponsored in the corresponding listings file.

## Setup services

The tracking and invoice topics link to service scopes and one-time checkout links in [services.mjs](services.mjs). Tool & Page hosts checkout on Payhip and accepts PayPal. Customers enter their store details in the Payhip checkout questions before paying. In Payhip, open Customers, find the paid order, and view its details to read the checkout answers. Confirm the setup and next steps using the purchase email.

For a tracking preview, use a separate preview and test inbox. Start the 30-day period when you send the preview URL.

The US$19 packing slip service covers one store, one template, and one paper size. Confirm the logo, fields, and paper size, then provide one full-shipment PDF and one split-shipment PDF. Set the template as the default after the merchant approves the samples and share the print instructions.
