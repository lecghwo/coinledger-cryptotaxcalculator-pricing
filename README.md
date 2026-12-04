# CoinLedger vs CryptoTaxCalculator: which is cheaper at 100, 1,000 and 3,000 transactions, is the price one-time or yearly, and when does the 14-day refund actually apply? (plus the 1099-DA box that stays blank)

At 100 transactions a year both tools start at $49. At 1,000, CoinLedger's Investor plan is $99. Around 3,000, CoinLedger sells a report for $199 as a one-time purchase for that tax year, while CoinLedger's own comparison page puts CryptoTaxCalculator (now trading as Summ) at $249 a year for the same volume. CoinLedger also lets you import your history and preview your gains before paying, and it charges per tax year rather than by subscription.

The rest of this covers every CoinLedger plan with the prices it publishes, the billing difference that changes what you pay in year two and three, the three conditions attached to that refund, and what both tools do about wallet-level cost basis now that Form 1099-DA leaves Box 1g empty for a lot of people.

## Quick take before you read the rest

- **Under 100 billable transactions, one tax year:** CoinLedger Hobbyist, **$49**. Import first, look at the numbers, then decide whether the report is worth paying for.
- **100 to 1,000 transactions:** Investor, **$99**. Both published ladders land on $99 at the 1,000 mark, so this tier is decided on features, not price.
- **Around 3,000 transactions:** Pro, **from $199**, one-time. CoinLedger's comparison page prices Summ at $249 a year at this volume.
- **Filing three or four back years at once:** read the subscription terms on the other side before defaulting to CoinLedger. CoinLedger charges for each tax year separately; one Summ subscription covers years back to 2013.

👉 [See CoinLedger's current report prices and start a free import](https://coinledger.io/pricing?fpr=jvdnw8)

## Every CoinLedger plan, with the prices it actually publishes

| Plan | Billable transactions | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Portfolio Tracking (free) | Unlimited imports, report preview, no downloadable tax forms | $0 | No card required | [Start free](https://coinledger.io/pricing?fpr=jvdnw8) |
| Hobbyist | Up to 100 | $49 | One-time, per tax year | [Get Hobbyist](https://coinledger.io/pricing?fpr=jvdnw8) |
| Investor | Up to 1,000 | $99 | One-time, per tax year | [Get Investor](https://coinledger.io/pricing?fpr=jvdnw8) |
| Pro | Up to 3,000, higher volumes priced in-app | $199+ | One-time, per tax year | [Get Pro](https://coinledger.io/pricing?fpr=jvdnw8) |
| Unlimited | 10,000+ | $499 per the help centre; a January 2026 comparison listed $299 | One-time, per tax year | [Check your tier](https://coinledger.io/pricing?fpr=jvdnw8) |

Two price discrepancies are worth knowing before you budget.

The pricing page publishes Hobbyist at $49, Investor at $99 and Pro at $199+, and doesn't show an Unlimited price at all. CoinLedger's help centre lists Unlimited at **$499** for accounts with 10,000+ transactions, and a checkout example inside that same help article shows Hobbyist at **$49.99**. A third-party comparison published in January 2026 listed Unlimited at **$299**. All three numbers come from CoinLedger-adjacent sources at different times, and they don't reconcile. If your count sits above 3,000, the tier price is quoted inside the app, so pull that number before you commit rather than planning around any figure you read online.

The pricing page also states that reports are sold for tax years 2010 through 2025, and reports for 2018 and earlier carry a 15% discount.

## The billing difference that shows up in year two

CoinLedger sells a report, not a subscription. Each tax report is a one-time purchase tied to one tax year, nothing renews in December, and if you file again next year you buy again. Checkout is card-based.

Summ sells an annual subscription, with published plans running from **$49 to $499 a year**. Its own documentation makes a point that matters here: the subscription is priced per year, not per tax year, and one annual subscription covers calculations as far back as 2013.

That single sentence reshuffles the comparison for anyone filing late returns. Say you owe filings for four years and each year has under 100 transactions. On CoinLedger that's four separate report purchases at $49 each, about $196, because the per-tax-year discount only kicks in for 2018 and earlier. On Summ it's one annual subscription covering all four years. The opposite case is a single-year filer who wants the job finished: CoinLedger doesn't auto-renew, so there's no second charge to forget about.

👉 [Check which CoinLedger tier your transaction count falls into](https://coinledger.io/pricing?fpr=jvdnw8)

## Billable transactions: what the counter leaves out

Two deductions sit in CoinLedger's help centre rather than on the pricing page, and both can drop you a tier.

Self-transfers between wallets you own aren't counted as billable. The help centre also says it deducts up to **$25 worth of staking and interest micro-transactions** from the billable count. A wallet-heavy history full of internal moves and dust-sized rewards often prices lower than a raw CSV row count suggests, so count billable transactions instead of imports before picking a plan.

Upgrades cost only the difference between tiers. Downgrades aren't allowed, according to an October 2026 review that walked through the checkout flow, which is the practical argument for cleaning up duplicates and unmatched transfers before you choose an allowance rather than after.

## Where the two tools actually differ

| Capability | CoinLedger | CryptoTaxCalculator / Summ |
| --- | --- | --- |
| Chain and DeFi coverage | Ethereum, Solana, Polygon, Arbitrum, Base, Avalanche, Bitcoin ordinals, DeFi staking and LP classification; 500+ exchange and wallet integrations, 500+ DeFi protocol integrations (brand's own page) | Supporters cite wider coverage: 3,500+ integrations per one January 2026 comparison, 1,000+ per another, including Cosmos, Polkadot and bridges |
| Margin and perps | Sources conflict; one comparison table marks it unsupported, another says the plan matrix lists it | Listed as supported |
| Cost basis methods | FIFO / LIFO / HIFO | FIFO / LIFO / HIFO plus country-specific rules |
| Tax software exports | TurboTax Online and Desktop, TaxAct, H&R Block, TaxSlayer, FreeTaxUSA, Form 8949, Schedule D | Form 8949, Schedule D, TurboTax Online and Desktop, H&R Block, TaxAct, CPA collaboration portal |
| Rev. Proc. 2024-28 wallet tracking | Safe Harbor wizard plus per-wallet tracking | Dedicated wallet-by-wallet transition mode, per-wallet specific ID / HIFO / FIFO |

The margin trading row deserves a caution rather than a verdict. A third-party comparison table marks CoinLedger as not supporting margin trading while Summ does; another source describes CoinLedger's plan matrix as listing margin trading. If perps or margin trades are in your history, ask CoinLedger support directly before paying, because the public sources disagree.

## The filing rule that makes wallet-level tracking non-optional

Since 1 January 2025, US filers can't pool cost basis across wallets. Each custodial account or self-custody address needs its own basis, tracked under FIFO or a consistently applied specific identification method such as HIFO or LIFO, per IRS Rev. Proc. 2024-28. Form 8949 Column (e) is where that verified wallet-level basis goes.

Form 1099-DA adds a wrinkle. Box 1g (Cost Basis) is only filled in for covered digital assets acquired inside the same broker account on or after 1 January 2026. Assets bought earlier, or transferred in from self-custody and reported as noncovered, arrive with Box 1g blank, and the taxpayer has to supply the wallet-level basis in Column (e) personally. A blank box isn't a zero basis, but it will be treated as one if you don't fill it.

Both platforms claim to handle this. CoinLedger advertises a built-in Safe Harbor wizard with per-wallet cost basis tracking; Summ advertises a wallet-by-wallet transition mode. If you switch tools partway through, export your full transaction ledger plus a per-wallet ending tax lot snapshot dated 31 December, or the allocation you established doesn't carry over.

## Refunds, gotchas, and who should skip both

CoinLedger's 14-day refund applies only when **all three** conditions are met: the request lands within 14 days, no report has been downloaded, and support verifies a bug or product limitation. Download the report and the window is effectively shut, which is the real reason to use the free preview first and read the output before paying.

Summ's user feedback is more mixed on data quality. Reviewers report historic imports inflating balances, along with cost surprises and import errors, and the recurring advice is to audit every import before filing. Its plans also start at a paid tier with no free report plan listed on one comparison page.

CoinLedger's human services sit outside the self-serve ladder. An October 2026 review lists Expert Review at $699 (a $1,199 expedited option appeared in-app), with Done For You starting at **$3,500**, and a separate comparison describes done-for-you quotes around $3,500 on three to four week timelines. Those are separate products from the $49 to $199 reports, and no official page we reviewed publishes them as a price list.

Neither tool earns its fee for a buy-and-hold investor with a handful of trades on one exchange. A spreadsheet and a CPA cost less than $49, and a software import can introduce errors that weren't there.

## Which one to pick

- **One tax year, under 100 billable transactions:** CoinLedger Hobbyist at $49, after a free preview.
- **100 to 1,000 transactions:** $99 on both published ladders. Take CoinLedger if you export into TurboTax, TaxAct, H&R Block, TaxSlayer or FreeTaxUSA; take Summ if your history leans on Cosmos, Polkadot or bridge activity.
- **Around 3,000 transactions:** CoinLedger Pro from $199 once, against $249 a year on CoinLedger's own comparison of Summ.
- **Margin or perps in your history:** confirm support in writing before buying either, given the conflicting public sources.
- **Several back years at once:** price one Summ subscription against CoinLedger's per-tax-year purchases. This is the case where the subscription model can undercut a cheaper headline rate.
- **US filer with a messy multi-wallet history:** CoinLedger's error reconciliation and its Safe Harbor wizard are the stronger fit, and its own comparison page targets US filers.

## Before you pay

Count billable transactions with self-transfers and duplicates removed. Decide how many tax years you're actually filing. Check for margin or perpetual futures trades. Remember that downloading a report ends the refund option, so the free preview is doing real work.

On the discount: we were given **CRYPTOTAX10** as a 10% code for coinledger.io. No page reviewed for this article confirms it's currently live, so enter it at checkout and go with whatever the cart displays; the confirmed discounts are the 15% off reports for 2018 and earlier.

👉 [Start with the free CoinLedger preview, then pay only if the report fits](https://coinledger.io/pricing?fpr=jvdnw8)
