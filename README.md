# roxybrowser review: what each plan really costs, whether the free tier is enough, and who should skip it (full price table + the refund rule most reviews miss)

RoxyBrowser's published rate card starts at $0.80 per profile on the smallest paid tier and drops to $0.03 once you pass 50,000 profiles, with a free tier and a 7-day trial sitting in front of it. The automation API works on every plan, including the free one, which is unusual at this price. What you trade for that price is a short track record, no mobile app, and a subscription that cannot be refunded once paid.

This review covers the current plan structure, what is actually bundled at each tier, the add-on costs that never appear on the pricing card, and the cases where a more established browser is the better buy.

> **Quick recommendation:** most people should start on the free tier or the 7-day trial, then buy the smallest paid tier that fits their profile count. The 11–50 profile band at $0.25 per profile is where the price stops being a rounding error, and it is enough for a typical e-commerce or social media operation.
> 👉 [Check the current RoxyBrowser plans and free tier](https://roxybrowser.com/invite/coupons)

## Full plan comparison

The table below reproduces the per-profile rate card as published on the vendor's own pricing page (snapshot dated 20 September 2026), plus the free tier and add-ons. Prices are in USD, per profile, per billing interval. Terms of 30, 90, 180 and 360 days are available, and the 360-day term carries the largest discount.

| Plan | Profiles | Price per profile | Log retention / API | Get it |
| --- | --- | --- | --- | --- |
| Free | 2 profiles (earlier 2026 reviews said 5) | $0 | — / 50 req/min | [Start free](https://roxybrowser.com/invite/coupons) |
| Basic | 1–10 | $0.80 | 7 days / 100 req/min | [Basic 1–10](https://roxybrowser.com/invite/coupons) |
| Basic | 11–50 | $0.25 | 7 days / 100 req/min | [Basic 11–50](https://roxybrowser.com/invite/coupons) |
| Basic | 51–100 | $0.20 | 7 days / 100 req/min | [Basic 51–100](https://roxybrowser.com/invite/coupons) |
| Pro | 101–500 | $0.15 | 15 days / 200 req/min | [Pro 101–500](https://roxybrowser.com/invite/coupons) |
| Pro | 501–1,000 | $0.12 | 15 days / 200 req/min | [Pro 501–1,000](https://roxybrowser.com/invite/coupons) |
| Business | 1,001–5,000 | $0.10 | 30 days / 300 req/min | [Business 1,001–5,000](https://roxybrowser.com/invite/coupons) |
| Business | 5,001–10,000 | $0.08 | 30 days / 300 req/min | [Business 5,001–10,000](https://roxybrowser.com/invite/coupons) |
| Enterprise | 10,001–50,000 | $0.05 | 60 days / 500 req/min | [Enterprise 10,001–50,000](https://roxybrowser.com/invite/coupons) |
| Enterprise | 50,000+ | $0.03 | 60 days / 500 req/min | [Enterprise 50,000+](https://roxybrowser.com/invite/coupons) |

Two add-ons sit outside the table: an additional team member costs **$5, charged once**, and an additional team workspace costs **$10, also charged once**. Neither is a monthly fee, which is worth noting because most antidetect browsers bill seats by the month.

Treat the per-profile figure as a rate card rather than a quote. One October 2026 hands-on review quotes 100 profiles at **$28 per 30 days**, or **$16.80 per month on the 360-day term**, which works out to a 40% discount for the long commitment. That is a real checkout number and it does not match a straight multiplication of the 51–100 tier rate. Price your own profile count in the cart before you commit.

## What you actually get for the money

**Fingerprint isolation across the standard vectors.** Each profile configures its own user agent, language, timezone, WebRTC, Canvas, WebGL and audio signals, and the browser aligns timezone, WebRTC and locale strings with whatever IP you assign. Reviews published in 2026 disagree on how many parameters the interface exposes: a June 2026 review counted 160+, a May 2026 review counted 210+. The official product page is the only place to settle that number, and it matters less than whether the vectors you care about are covered, which they are.

**A local API that works on the free plan.** The API listens on a local port and authenticates with a token from the client. Selenium, Puppeteer and Playwright are all supported, and scripts can create profiles from saved templates. Rate limits step up with your plan: 50 requests a minute on Free, 100 on Basic, 200 on Pro, 300 on Business, 500 on Enterprise. When a competitor blog claimed in January 2026 that automation hooks were "limited," that was wrong even then, and it is clearly wrong now.

**Natural-language automation.** The Roxy AI Agent takes a plain prompt such as "open the first 10 windows, log in, and pull product listings from the target page" and runs it without Python or Selenium. It is available on the free plan, and MCP support was added in October 2025 if you want to wire it into an external agent stack.

**Team controls.** Workspaces separate projects, roles control who touches which profiles, and an operation log records activity for 7 to 60 days depending on the plan. Window sync lets one operator drive many profiles at once, which is the feature bulk QA and catalogue updates actually depend on.

**Platform coverage.** Windows 10 and later (including 32-bit), macOS 12 and later on both Apple Silicon and Intel, and Ubuntu 22.04 and later. There is no mobile app and no cloud phone.

**Performance under load.** A seven-day hands-on test on Windows 11 with 32GB of RAM and an i7 ran 50 concurrent profiles with peak memory around 68%, and found zero data crossover across 80 test profiles. A separate Reddit user reported running 60 profiles without a CPU spike. Neither is a stress test at Business scale, but both suggest the desktop client is not the bottleneck for a few dozen windows.

## Where it falls short

**The brand is young and the community is small.** A June 2026 review scored it 7/10 on reputation and reliability, purely because it lacks the years of public scrutiny that established names carry. Reddit threads about it are short, and a reviewer on Trustpilot praised the speed while having little to compare it to. G2 sits at **4.7/5 from 33 reviews** as of November 2026, which is a good score on a small sample.

**Storage and sync are genuinely unclear.** A January 2026 review stated flatly that profiles live only on the local machine with no cloud backup. A June 2026 review described cross-device profile sharing as "effectively cloud-backed." G2 reviewers praise a "Transferring Profiles" feature, and the October 2026 pricing snapshot lists profile transfers as a paid-plan feature. The consistent reading: profiles are local, and there is a migration tool to move them between machines. Do not assume automatic cloud sync, and ask support directly if your team needs it.

**Proxy handling depends on what you mean by built in.** RoxyBrowser sells its own RoxyIP proxy product and supports per-profile binding in about 30 seconds, which is a clean workflow. Whether a plan includes any proxy traffic, and how it is billed, is not stated on the price list. A January 2026 review said there were no built-in proxies at all and that you had to bring your own; later reviews describe an integrated residential layer. Budget for proxies as a separate line item until the vendor confirms otherwise.

**The extension centre is thin.** G2 reviewers specifically ask for extensions grouped by social platform. If your workflow leans on a long list of marketplace or ad tools, check that your specific ones install cleanly before you pay.

**CAPTCHAs are not solved for you.** The seven-day test found roughly 10% of dynamic slider CAPTCHAs on stricter gateways still needed a human.

**Some criticism comes from competitors.** A January 2026 review published by Multilogin called the interface a near-copy of GoLogin's and the team features "pretty simple." That is a direct competitor's blog, and the same article contradicts itself on automation by listing API support in its own FAQ. Weigh it accordingly.

## The costs that are not on the price card

**There are no refunds.** The vendor's refund policy states plainly that software purchases are non-refundable once paid, and points you at the trial instead. This is the single most important line in the whole contract and almost no review mentions it. Test on the free tier or the 7-day trial before you pay for 360 days.

**Renewal is automatic unless you act.** The same policy requires you to give notice of non-renewal **two working days before your plan expires**. Miss that window and the next cycle is deducted from your account balance automatically. Set a calendar reminder for two days before your term ends.

**Account bans are explicitly your risk.** The terms of service disclaim liability for account suspensions, fund freezes or business losses, and reserve the right to terminate accounts without refund for platform-terms violations.

**Proxy traffic is extra.** An early 2026 competitor review put proxy traffic at $3/GB and extra workspaces at $10 per month. The workspace figure is now confirmed as a $10 one-time charge, so that older number is stale. Proxy traffic pricing is not published.

Running total for a realistic mid-size setup: 50 profiles on the Basic tier at $0.25 each is **$12.50 per interval**, plus one extra seat at $5 once, plus whatever your proxies cost. That is the number to compare against a flat-rate competitor, not the headline rate.

## Who should skip it

**Operators with high-value accounts.** If a ban on one account costs you four figures, pay for a browser with a decade of public detection history. AdsPower is the usual pick for teams already invested in macro builders and structured RPA. Multilogin targets enterprises that want engineering rigour and a long reliability record above all else.

**Anyone who needs mobile.** There is no iOS or Android app, and G2 reviewers ask for one repeatedly. If your operation runs on phones, this is not the tool.

**Teams that need governance, not just permissions.** Roles, workspaces and logs are all present, but the audit trail tops out at 60 days on Enterprise. Regulated or enterprise-scale operations that need long retention and formal access reviews will find it thin.

**People who want flat, predictable billing.** Per-profile, volume-tiered pricing punishes bad estimates. Overshoot your tier and the bill moves; undershoot and you have paid for idle profiles.

## FAQ

**Is there really a free plan?**
Yes, and it is permanent rather than a trial. The profile allowance is where sources diverge: reviews from the first half of 2026 said 5 profiles free, while the most recent published snapshot of the vendor's price list shows 2. Either way, it costs nothing to check, and the AI agent and API are included on it.

**Is there a trial?**
Yes, a 7-day trial. A June 2026 review said the trial raises the allowance to 10 profiles. The vendor also sells 1-day and 7-day passes for short tests.

**Can I move profiles to another computer?**
Yes, through a transfer feature that is available on paid plans. What is not confirmed is automatic cloud sync, so plan on exporting and importing rather than logging in anywhere and finding your profiles waiting.

**Which automation frameworks work?**
Selenium, Puppeteer and Playwright, through a documented local API, plus MCP servers and a natural-language agent for people who do not want to write scripts at all.

**What happens if I want to cancel?**
You notify support at least two working days before the term ends, or the next cycle is charged automatically. Money already paid is not returned.

## How to choose, in one pass

Run the numbers against your actual profile count, not your aspirational one.

- **Testing the waters:** free tier first, then the 7-day trial. No payment, no refund risk.
- **Under 10 profiles:** the $0.80 rate is steep per profile but the total is small. Fine for a solo operator.
- **11 to 100 profiles:** the $0.25 and $0.20 bands are the sweet spot, and where most e-commerce and affiliate setups land. Take the 360-day term only after the trial proves the workflow.
- **100 to 1,000:** Pro at $0.15 or $0.12, plus the 200 req/min API ceiling if you are scripting heavily.
- **Over 1,000:** you are in Business or Enterprise territory, where the 30 to 60-day logs and 300 to 500 req/min limits start to matter more than the per-profile price.

Two things to confirm before you enter card details: the total in the cart for your exact profile count and term, since the rate card is not the checkout total, and whether you need to supply your own proxies or the plan includes traffic.

👉 [Start with the free plan or the 7-day trial and price your own profile count](https://roxybrowser.com/invite/coupons)
