# PEM Checker

**Try it:** https://lusandanongogo.github.io/pem-checker/

An illustrative checker for fintechs looking at South Africa's new activity-based payments rules. Pick what your business does, and it shows which category of the SARB's draft authorisation framework applies, the minimum capital, the gaps, and when you would apply.

## Read This First

The rules are still in draft. PEM Checker follows the SARB's third draft authorisation framework, published for comment in May 2026. The final version was due by the end of November 2026, and as of 8 December 2026 I had not found it published. Results are a reading of the draft, not advice, and may change when the final text comes out.

## What It Does

- **Category And Capital:** maps six common activities (wallets, merchant collections, acquiring, payment initiation, domestic remittance, closed-loop systems) to the draft's groups and tiers. Where a business does several things, it uses the highest single capital amount, as the draft does (Annex D, para 2.4.1).
- **Readiness Gaps:** checks local incorporation, segregated customer funds, independent compliance and internal audit, fit and proper assessments, risk and cyber controls, and FIC registration, each linked to the paragraph it comes from.
- **What "Direct Access" Means:** clearing opens up to designated non-banks, but direct settlement at the Reserve Bank stays limited to banks and a few others (paras 18.1, 20.4.1). Most non-banks will still settle through a participant or a designated settlement system.
- **Sponsor Versus Mostly Direct:** a break-even calculator comparing per-transaction sponsor fees with the fixed costs and held capital of going direct. All fees are the user's own assumptions.
- **Application Windows:** the draft's transitional timeline from Annexure E.

## Try This Example

Click **Try An Example**. A small fintech that runs wallets and collects money for merchants lands in Group A (e-money, Tier 2, R5 million capital) and Group D (third-party payments, Tier 2). With R2,5 million in capital and three controls missing, it shows **Not Yet** and lists what to fix first.

## Tech

Plain HTML, CSS and JavaScript in one `index.html`, with no build step and no backend. Nothing entered leaves the browser.

## Sources

- [SARB, Draft Authorisation Framework, third draft, May 2026](https://www.resbank.co.za/content/dam/sarb/publications/prudential-authority/pa-public-awareness/communication/2026/prudential-communication-10-of-2026/Annexure%20D-%20Draft%20Authorisation%20Framework.pdf)
- [SARB, Payments Ecosystem Modernisation Programme](https://www.resbank.co.za/en/home/what-we-do/payments-and-settlements/pem)
- [SARB, NPS Framework and Strategy Vision Update, 26 Nov 2026](https://www.resbank.co.za/en/home/publications/publication-detail-pages/other-publications/2026/nps-vision-update)
- [Polity, third draft published for comment, May 2026](https://www.polity.org.za/article/south-africas-payments-regulatory-framework-third-draft-of-authorisation-framework-published-for-comment-2026-05-22)
- [Electronic Payments International, 19 Oct 2026](https://www.electronicpaymentsinternational.com/news/south-africa-to-open-payments-system-to-non-banks/)
- [Electrum, PEM in 2026, 9 Nov 2026](https://blog.electrum.co.za/pem-in-2026-five-shifts-that-matter-for-2027)

## Disclaimer

Independent student project, not affiliated with the South African Reserve Bank. Not legal or regulatory advice.

Built by [Lusanda Nongogo](https://github.com/LusandaNongogo). See also [Thengisa](https://lusandanongogo.github.io/thengisa/), a sales book demo for informal traders.
