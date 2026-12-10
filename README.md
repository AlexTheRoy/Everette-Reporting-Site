# Everette Insurance Group Reporting Site

Static client reporting site for Everette Insurance Group (GOAL account #650), deployed on Vercel.

## Structure

- `index.html`: hub with Campaign Reports and Website & Research sections
- Campaign Reports (12-09-26 edition, data through Dec 9, 2026; last 3 months Sep 10 through Dec 9, since launch Oct 8, 2025 through Dec 9, 2026):
  - `Everette-Campaign-Overview-Last-3-Months-12-09-26.html`
  - `Everette-Home-Campaign-Performance-Last-3-Months-12-09-26.html`
  - `Everette-Monthly-Sales-by-Source-12-09-26.html`: since launch
  - `Everette-Source-ZIP-Sales-12-09-26.html` and `Everette-ZIP-Sales-12-09-26.csv`: since launch
  - `Everette-Producer-Pipeline-12-09-26.html`: Last History Author from the Dec 9 status file
  - `Everette-Inbound-Call-Review-12-09-26.html`: since launch, Arizona time
  - `Everette-Most-Valuable-Prospect-12-09-26.html`: Home shopper attributes that hold the most binds, 30 days to all time (GOAL Analytics)
  - `Everette-Lead-to-Sale-Gap-Analysis-12-09-26.html`
- Website & Research: to be added (Arizona demographic and home-risk research, website SEO audit)
- `vercel.json`: clean URLs, security headers, `noindex`

No build step. Push to `main` and Vercel redeploys.
