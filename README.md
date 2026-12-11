# GrandAura — Banquet & Convention

Responsive, buildless website. Open with any static server; no dependencies or build step.

## Publish on GitHub Pages

Create the public repository `grandaura`, push this directory to its `main` branch, then choose **Settings → Pages → Source → GitHub Actions**. The included deployment workflow publishes the site.

Set the custom domain to `convention.zedqhub.com` in Pages settings. At the DNS provider for `zedqhub.com`, set:

- Type: CNAME
- Name: convention
- Target: anoopvalsan.github.io

Remove conflicting DNS records for this subdomain. Enable **Enforce HTTPS** after GitHub issues the certificate.

## Contact form

The form posts to FormSubmit for delivery to `anoopvalsan@gmail.com`. The recipient must activate the form using FormSubmit's verification email after the first submission. Delivery has not been verified. No email or telephone contact details are displayed on the site. FormSubmit provides spam protection; the website includes a honeypot. The success URL is `/thank-you/` on the custom domain. The form sends name, email, occasion, optional date and message to FormSubmit; the visitor sees a privacy notice covering enquiry use.

## Content and images

GrandAura-specific capacities, amenities, testimonials, location and claims are intentionally not invented. The photographs are illustrative Unsplash imagery and labelled accordingly. Replace the images with licensed GrandAura photographs before presenting them as the actual venue. Inspiration: https://meenooz.com/; no source text or venue claims were copied.

Image sources:
- Hero: https://images.unsplash.com/photo-1519225421980-715cb0215aed
- https://images.unsplash.com/photo-1519167758481-83f550bb49b3
- https://images.unsplash.com/photo-1511795409834-ef04bbd61622
- https://images.unsplash.com/photo-1475721027785-f74eccf877e2

Fonts: DM Sans and Manrope via Google Fonts. Icons: inline SVG, no icon dependency. Animations respect reduced-motion preferences. Gallery uses a keyboard-accessible native dialog.

About-section image: AI-generated illustrative Kerala wedding hall, created with the built-in image generation tool. Not an actual venue photograph.
