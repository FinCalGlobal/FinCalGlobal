# FinCalGlobal SEO release notes

## Release of 13 December 2026: five more explainer videos on their pages

### What changed
- **New video cards** on five calculator pages, using the YouTube uploads:
  - `/student-loan/`: Student loans, explained (GkYswiiFHW8)
  - `/mortgage-loan/`: Mortgages, explained (fBQf5vHX3m8)
  - `/loan-prepayment/`: Prepaying a loan, explained (DGDHCFe2B_E)
  - `/debt-payoff/`: Paying off debt, explained (T_yOdXz6cYA)
  - `/compound-interest/`: Compound interest, explained (YV9pLlGJzuE)
- Each card loads the video only when the visitor presses play, with a "Watch on YouTube" link as a fallback, like the existing EMI, personal loan and structured loan videos.
- **Structured data:** each of the five pages now has a VideoObject in its JSON-LD, and its sitemap date is updated.
- **Cleaner shared pages:** where two calculators share a layout (EMI and personal loan; structured and student loan), each page's HTML now holds only its own video.

## Release of 2 December 2026 (second): one calculator per page

### What changed
- **Each URL's HTML now holds only its own content.** Before, every page carried the markup of all 58 views and hid the others with JavaScript. Now `/emi-calculator/` contains only the EMI calculator, its explanation, FAQs, video and related links, plus the shared header and footer. The same applies to every page.
- **Pages are about half the size:** around 550 KB instead of around 1,070 KB each. Most of what's left is the shared calculator script, now minified.
- **The EMI page went from about 21,300 words of HTML to about 1,000,** none of them from other calculators.
- **Links still work:**
  - The top menu and sub-tabs go to real page addresses, such as `/mortgage-loan/`.
  - Old links such as `fincalglobal.com/#car-loan` redirect to `/car-loan/`.
- **No change to URLs, titles, descriptions, structured data or the sitemap.**

### How the shared script stays safe
The calculator script is still shared by all pages, so it now handles missing parts of other calculators quietly:
- A lookup for an element that isn't on the page returns a harmless stand-in.
- Each setup step runs on its own, so one calculator's code can't stop another's.

### Checks run before release
- **Before-and-after comparison:** all 60 pages were opened in a browser in the previous build and this one. The visible calculator, its results, chart elements and table rows were identical on every page.
- **Interactive check:** on all 55 calculators, the inputs and a dropdown were changed, and the results matched the previous build exactly. There were no script errors.
- **PDF downloads:** tested on the EMI, compound interest and break-even calculators.
- **Navigation:** the top menu, sub-tabs and old `#` links were checked.
- **Structured data:** revalidated on all 60 pages, with zero errors.

### Next steps (planned)
- Split the shared script so each page loads only its own calculator's code, which makes pages much smaller.
- A Financial Guides section and a Sri Lanka calculators hub.

## Release of 2 December 2026 (first): trust pages, related links and structured data

### New
- **About & Methodology page** at `/about/`: who runs the site, how each group of calculators works (formulas, compounding, tax sources and the date they were last checked, exchange-rate sources, rounding), how accuracy is checked, advertising independence, the financial disclaimer and how to report errors.
- **About & methodology link** in the footer of every page.
- **Related calculators** on all 55 calculator pages: 3 to 6 links to calculators on the same topic (for example, the EMI calculator links to personal loan, car loan, mortgage, loan comparison, loan prepayment and debt payoff). The links are in the page HTML itself, so search engines see them without running JavaScript, and they use clean URLs such as `/car-loan/`.

### Structured data
- Every page is dated `dateModified: 2026-12-02`.
- Each calculator's `WebApplication` now has a stable `@id` (for example `https://fincalglobal.com/emi-calculator/#app`), linked both ways with its `WebPage` (`mainEntity` and `mainEntityOfPage`).
- `BreadcrumbList`, `FAQPage` and `VideoObject` items have stable `@id`s, and each `WebPage` points to its breadcrumb.
- `author` and `publisher` (the FinCalGlobal organisation) added to pages and calculators, plus a `<meta name="author">` tag.
- The About page is marked up as `AboutPage`, and the home page as `CollectionPage` with an `ItemList` of all 55 calculators.
- **Video upload dates unchanged:** they already include the time zone (`2026-11-24T00:00:00+05:30` for EMI and personal loan, `2026-11-29T00:00:00+05:30` for structured loan).

### Sitemap
- 60 URLs (the About page added), all with `lastmod` 2026-12-02. About and Services have priority 0.5.

### Fixes
- The page title shown in the browser tab now matches the HTML `<title>` on every page (the currency converter showed an older title after loading).

### Checks run before release
- All 60 pages: one valid JSON-LD block each, required properties present, every `@id` reference resolves within the page, page URLs match canonicals, and every FAQ question in the markup appears on the page.
- Sitemap and pages match exactly: no missing or extra URLs.
- All 60 pages load in a browser with no script errors. The visible calculator, title and related links were checked, and the footer and related links navigate to the right pages.

### After uploading
1. Search Console › URL Inspection › `https://fincalglobal.com/emi-calculator/` › **Test live URL**, and check the Video and Breadcrumbs results.
2. If the live test is clean, **Request indexing** for the EMI, personal loan and structured loan pages, then press **Validate fix** on the video report.
3. Submit the sitemap again, and request indexing for `/about/`.

### Not in this release (planned)
- Splitting each page so its HTML holds only its own calculator and content.
- A Financial Guides section of in-depth worked-example articles.
- A Sri Lanka calculators hub.
- AdSense, once the guides are in place.

## 3 December 2026 — Worked example (sample)
- EMI calculator page: new "Worked example" section — How much does a Rs. 5 million loan really cost over 5 years? Includes the calculation, a year-by-year chart and table, what it means, term/rate/extra-payment scenarios with one-click "Try" buttons, and a button that loads the example into the calculator.
- Only the EMI calculator has it for now; other calculators will follow once the format is approved.

## 3 December 2026 — Worked examples on 15 calculator pages
- Added a "Worked example" section (question-led steps: calculation, chart, table, explanation, scenarios with one-click "Try" buttons, and "Load this example") to: personal loan, mortgage, car loan, leasing, loan comparison, loan prepayment, refinance, debt payoff, credit card payoff, compound interest, fixed deposit, SIP, retirement planning and savings goal (plus the EMI calculator sample).
- Every figure was checked against the site's own calculators.
- Try buttons are easier to see in dark mode.

## 3 December 2026 — Short worked examples on 21 more pages
- Added a compact worked example (question, scenario, 3–4 result tiles, short steps, one "what if" table with Try buttons, and "Load this example") to: CAGR, ROI, stock profit, dividend yield, NPV/IRR, payback, cash flow, break-even (with revenue vs cost chart), profit margin, markup/margin, pricing, sales target, cash runway, inventory, net worth, take-home pay, income tax, gratuity, pension fund, inflation and Rule of 72.
- Tax examples state the tax year (Sri Lanka 2026/27) and flag the Budget 2027 proposals as not yet law.
- Retirement planning: "Load this example" now loads the required monthly saving, so the calculator shows the plan on track.
- Fixes: chart axis labels, dark-mode answer colour, and tables on phones now scroll inside their box instead of widening the page.

## 3 December 2026 — Quick examples on 6 utility calculators
- Added a short "Quick example" (question → example → calculation → result → 1–2 tips → load into calculator) to: percentage (including % change and "X is what % of Y"), discount, tip, bill splitter, unit price and currency converter.
- The currency example reads the converter's own rate, so it always shows the current live rate and its date instead of a fixed figure.

## 7 December 2026 — 15 new calculators
- **New pages (70 calculators in all):**
  - Loans: loan affordability (`/loan-affordability/`), home affordability (`/home-affordability/`), rent vs buy (`/rent-vs-buy/`), APR and effective rate (`/apr-calculator/`), gold loan and pawning (`/gold-loan/`).
  - Savings: simple interest (`/simple-interest/`), sinking fund (`/sinking-fund/`).
  - Retirement: EPF and ETF for Sri Lanka (`/epf-etf-calculator/`).
  - Tax & salary: salary increase (`/salary-increase/`), overtime pay (`/overtime-pay/`), freelance hourly rate (`/freelance-rate/`), leave encashment (`/leave-encashment/`).
  - Everyday: electricity cost by appliance (`/electricity-cost/`), fuel and trip cost (`/fuel-cost/`), age and date difference (`/age-calculator/`).
- Each new page has the usual results panel, chart, table, PDF download, a worked example in rupees with "Try" buttons, related links, an article with one FAQ, structured data (WebPage, BreadcrumbList, WebApplication, FAQPage) and its own social image.
- The electricity calculator uses one average rate per kWh. It does not model tiered tariffs or fixed charges, so users enter their bill total ÷ units used.
- Added the new pages to the sub-tabs, the home page lists and its ItemList, the sitemap, and the related links of 12 existing pages (for example, mortgage → home affordability).
- Every page's `dateModified` and sitemap `lastmod` is now 2026-12-07.

### Checks run
- Every worked-example figure was worked out separately and matched the calculators' own results, including every "Try" button.
- All 60 existing pages were opened in the previous build and this one: the visible content was identical apart from the new links, with no script errors.
- All 15 new pages were opened at their own addresses: one calculator per page, correct title, active sub-tab, static related links, and no script errors. Old `#` links (for example `/#gold-loan`) still redirect to the page.
- Structured data parses on all 75 pages.

