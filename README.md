# Instant Fence Estimate Calculator

## What this is

A single-file static website that gives homeowners an instant ballpark fence quote and captures their contact details as a lead before revealing the estimate. Everything — markup, styles, pricing logic — lives in `index.html`, and per-client setup means editing only the `CONFIG` object at the top of its `<script>` block.

## Per-client setup checklist

Sales call → live:

- [ ] Business name, phone, city, license line
- [ ] Brand color (grab it from their logo)
- [ ] Pricing: per-foot rates, gate prices, removal rate. Set these WITH the client on the kickoff call.
- [ ] Formspree endpoint connected and tested
- [ ] Deployed + embed snippet sent

## CONFIG reference

All per-client changes happen inside the `CONFIG` object near the top of the `<script>` block in `index.html`. Do not edit anything below the "Template internals" divider.

| Key | What it controls |
| --- | --- |
| `business.name` | Full business name. Shown in the header, the browser tab title, and the footer. |
| `business.short` | Short name used in running copy ("North Ridge reviews your details") and the estimate CTA ("Call North Ridge now"). |
| `business.phone` | Phone number in display format. Shown in the header and used (digits only, `+1` prefixed) for both `tel:` links. |
| `business.area` | Service-area tagline. Shown under the business name in the header and in the footer. |
| `business.license` | Footer license line, e.g. `"IN License #F-12345"`. |
| `brand.color` | Primary brand color. Drives buttons, selected states, and accents — pull it from the client logo. |
| `brand.colorDark` | Button hover shade, roughly 12% darker than `brand.color`. |
| `pricing.fenceTypes` | Array of fence options rendered as the type cards. Each entry: `id` (internal value), `label` (card text), `perFoot` (installed price per linear foot at 6 ft height; also the "from $/ft" hint), `icon` (one of `chainlink`, `wood`, `vinyl`, `aluminum`). |
| `pricing.heightMultipliers` | Multiplier applied to the per-foot price for each fence height (`"4"`, `"6"`, `"8"`). 6 ft is the 1.0 baseline. |
| `pricing.walkGate` | Price per walk gate, installed. |
| `pricing.driveGate` | Price per drive gate, installed. |
| `pricing.removalPerFoot` | Per-foot price for tearing out and hauling away an old fence. |
| `pricing.minimumJob` | Job minimum — the quote never goes below this, and a note appears when the minimum kicks in. |
| `pricing.rangeSpread` | Fraction that turns the subtotal into the low/high range (`0.14` = ±14%). Also quoted in the fine-print note. |
| `pricing.showPerFootHint` | Set `false` to hide the "from $/ft" labels on the type cards if the client hates showing rates. |
| `lead.endpoint` | Formspree endpoint URL for lead delivery. Leave `""` for demo mode (see below). |

## Connecting leads with Formspree

1. Create a free Formspree form at [formspree.io](https://formspree.io) and copy the endpoint URL (looks like `https://formspree.io/f/abcdwxyz`).
2. Paste it into `CONFIG.lead.endpoint` in `index.html`.
3. Set the notification email in Formspree to the client.
4. Submit a test lead through the calculator and confirm it arrives.

## Deploying

Free tier is fine on either host.

**Vercel** — from the project folder:

```sh
vercel --prod
```

Drag-and-drop alternative: go to [vercel.com/new](https://vercel.com/new) and drag the project folder onto the page (or push to a GitHub repo and import it).

**Netlify** — from the project folder:

```sh
netlify deploy --prod --dir=.
```

Drag-and-drop alternative: go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the project folder onto the page.

After deploying, point a subdomain at it, e.g. `estimate.clientdomain.com`, or use the embed snippet below.

## Embedding on an existing site

Hand the client this snippet for their site, with `YOUR-DEPLOY-URL` replaced by the live URL:

```html
<iframe src="https://YOUR-DEPLOY-URL" style="width:100%;
min-height:1200px;border:0;" title="Instant fence estimate">
</iframe>
```

## Demo mode

Leave `CONFIG.lead.endpoint` as `""` and the calculator runs in demo mode: everything works end to end, and instead of sending the lead anywhere it logs the full lead payload to the browser console. Use demo mode for sales demo videos (e.g. Loom walkthroughs).
