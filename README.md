# ReviewShield MVP — Zero-Investment Setup Guide

Yeh poora system **100% FREE ($0 investment)** par deploy aur run hota hai. Koi server, database ya paid API nahi chahiye.

## Files Included
- `index.html` — Mobile-first customer rating page (4–5 stars Google Review redirect, 1–3 stars private feedback form).
- `qr.html` — Printable QR Standee Card + High-Res PNG download + Ready Outreach Message generator.
- `businesses.json` — Saare clients ki config file (3 demo businesses already included).

## Step 1: 2 Minute Mein Online Live Karein (Free)
### Option A: Vercel (Recommended)
1. [github.com](https://github.com) par free account banayein aur nayi repository banayein (e.g. `review-shield`).
2. Is folder ki teeno files (`index.html`, `qr.html`, `businesses.json`) repo mein upload karein.
3. [vercel.com](https://vercel.com) par GitHub se login karein → **Add New Project** → apni repo select karein → **Deploy**.
4. Aap ko free HTTPS URL mil jayega (jaise `https://review-shield.vercel.app`).

### Option B: Cloudflare Pages (Free)
1. [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Upload Assets**.
2. Folder drag-and-drop karein aur deploy dabayein.

## Step 2: Live Test Links
Deploy hone ke baad yeh links kholein:
- Customer Rating Demo: `https://YOUR-SITE.vercel.app/?b=demo-dental`
- QR Standee Generator: `https://YOUR-SITE.vercel.app/qr.html?b=demo-dental`

## Step 3: Naya Client 30 Second Mein Add Karein
`businesses.json` open karein aur ek nayi entry add karein:
```json
"al-noor-clinic": {
  "name": "Al-Noor Clinic",
  "category": "Medical Clinic",
  "tagline": "Thank you for visiting us today!",
  "color": "#059669",
  "googleReviewUrl": "https://g.page/r/EXACT_LINK/review",
  "web3formsKey": "PASTE_FREE_WEB3FORMS_KEY",
  "logoUrl": "",
  "showRedirectNotice": true
}
```
1. **Google Review Link:** Client ke Google Business Profile / Maps se "Ask for reviews" link copy kar ke `googleReviewUrl` mein dalein.
2. **Private Feedback Email:** [web3forms.com](https://web3forms.com) par client ka (ya apna) email daal kar free Access Key lein aur `web3formsKey` mein paste karein. Jab tak key `YOUR_WEB3FORMS_ACCESS_KEY` rahegi, form safe **Demo Mode** mein kaam karega.
3. Save & push → `qr.html?b=al-noor-clinic` open kar ke QR download aur outreach message copy karein!

## Suggested Pricing
- **Free Trial:** 14 din bilkul free (no card needed).
- **US / UK / Canada:** $29–$49/month (ya $299/year).
- **Pakistan:** Rs. 3,000–5,000/month.
