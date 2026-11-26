# Block3Fund website

Public website for **Block3Fund**, a blockchain venture firm whose fund relies on **SEC Rule 506(b)**. It's a static site on GitHub Pages; the domain and DNS stay at Bluehost.

Plain HTML, CSS and a little JavaScript: no build step, no forms, no tracking.

## Site map

| File | Page |
|---|---|
| `index.html` | Home: what we do, focus areas, Academy, Praeclaris comparison, engage |
| `approach.html` | Thesis, 8-question diligence framework, risk principles, "what we don't do" |
| `academy/` | Blockchain Academy: `index` (with glossary) + 8 lessons: `blockchain-basics`, `bitcoin`, `ethereum`, `stablecoins`, `iso-20022`, `tokenization`, `security`, `regulation` |
| `praeclaris.html` | Start with Praeclaris: how Praeclaris.com introduces crypto, and why Block3Fund is still the place to engage |
| `engage.html` | Founders, partners, research/media, existing relationships (email links) |
| `about.html` | Mission, values, team, governance & compliance |
| `legal.html` | Important disclosures, privacy, impersonation warning |
| `assets/css/site.css` | All styling; brand colors at the top |

## How to edit

Open a file on github.com, click the pencil, edit, **Commit changes**. The site updates in about a minute. Header, notice bar and footer repeat in every page.

## 506(b) rules for this website (read before editing)

Block3Fund relies on Rule 506(b), which **prohibits general solicitation**. The public site may describe the firm in factual terms and educate, but must **never**:

- Mention fund size, terms, fees, minimums, target or past returns, case studies, or "invest now" / "join the fund" language
- Post a pitch deck, PPM, subscription documents or a public investor sign-up
- Name portfolio holdings as investment opportunities, or publish price predictions or "buy calls"
- Treat a password page or an accredited-investor checkbox as permission to show offering material

Offering information goes only privately, to eligible persons with whom the firm has a **pre-existing, substantive relationship** (see SEC C&DIs 256.23–256.36 and the 2015 Citizen VC no-action letter). Have securities counsel review any new page, social post or email template. Keep the notice bar, footer disclaimer and `legal.html`.

Also review the Academy at least twice a year; dates and rules (GENIUS Act rulemaking, ETPs, ISO 20022) change.

## Going live on block3fund.com (Bluehost)

1. Back up the current site in Bluehost.
2. **Domains → block3fund.com → DNS**:
   - `@` A records: replace the current ones with `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: CNAME → `keyston7.github.io`
   - **Leave the `mail` record, MX and TXT records alone** so email keeps working.
   - If Bluehost's CDN / Cloudflare is enabled for the domain, turn it off so GitHub can issue the HTTPS certificate.
3. GitHub repo **Settings → Pages → Custom domain** = `block3fund.com`, then **Enforce HTTPS**.
4. Create or confirm the mailbox **info@block3fund.com** (used on every page).
