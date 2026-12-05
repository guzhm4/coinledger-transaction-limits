# CoinLedger review: is the $49 report enough, what counts toward the 100-transaction cap, and when does the refund actually apply? (plan table, multi-year costs, and security notes)

CoinLedger is free crypto portfolio tracking plus a tax report you buy one year at a time: $49 for up to 100 transactions, $99 for up to 1,000, and from $199 for 3,000 or more. Importing, syncing unlimited exchanges and wallets, and previewing the full report cost nothing. You pay when you download the report, and the pricing page lists reports for tax years 2010 through 2025.

The plan question is where most people get stuck, because the tiers are sized by a transaction count that CoinLedger defines more narrowly than the number of rows you see on screen. This review walks through that count, what three back years actually cost, what has to be true before a refund is approved, which export routes still work for the 2025 tax year, and the security details that most write-ups leave out.

> **Quick pick:** a single tax year with fewer than 100 taxable transactions fits Hobbyist at $49. Between 100 and 1,000 transactions, or a year spread across several exchanges and wallets, fits Investor at $99. More than 3,000 transactions means Pro. 👉 [Compare the current CoinLedger plans and prices](https://coinledger.io/pricing?fpr=jvdnw8)

## All CoinLedger plans at a glance

Every paid tier buys a report for one tax year. It is not a subscription, and it does not cover earlier or later years.

| Plan | Transactions in the filing year | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Portfolio Tracking | Unlimited imports, no report download | $0 | Free | [Start a free account](https://coinledger.io/pricing?fpr=jvdnw8) |
| Hobbyist | Up to 100 | $49 | One-time, per tax year | [Get the Hobbyist report](https://coinledger.io/pricing?fpr=jvdnw8) |
| Investor | Up to 1,000 | $99 | One-time, per tax year | [Get the Investor report](https://coinledger.io/pricing?fpr=jvdnw8) |
| Pro | 3,000 or more | From $199 | One-time, per tax year | [Get the Pro report](https://coinledger.io/pricing?fpr=jvdnw8) |

Two things sit outside that table. A Help Center article lists an Unlimited tier at $499 for accounts with 10,000 or more transactions, and that tier does not appear on the pricing page at all. Above 3,000 transactions, extra capacity is bought inside the app, so the final Pro price is not shown until you are logged in. The pricing page also displays a dollar sign without naming the currency, which is worth a glance if you are filing outside the US.

The free tier is not a trial with a countdown. It includes exchange and wallet syncing, transaction classification, a gains overview, error reconciliation, and a full preview of the report you would be buying. What it excludes is the download itself, and that is the only thing the $49 buys you.

## What counts toward the 100-transaction limit?

CoinLedger counts billable activity in the tax year you selected, not every line in your dashboard. Buys, sales, trades, income, outgoing payments, gifts, merged transfers, and fees all count, including fees on failed transactions. Plain deposits and withdrawals recorded as non-taxable movements do not count, and neither does activity you have not classified yet.

There is one exemption that matters for small balances: staking rewards, interest, and small payments whose combined value is $25 or less can be left out of the count.

If a late import pushes you past your tier, CoinLedger charges only the difference to move up. There is no downgrade path, so choosing a tier before your imports are clean can lock you into a larger one than you needed. Clean up duplicates and ignored records first, then buy.

The gap between Hobbyist and Investor is where people misjudge. A wallet that received a few airdrops, a handful of DeFi swaps, and two exchange accounts can pass 100 taxable events in a single year without feeling like active trading. Going from 100 to 1,000 transactions doubles the price, and Pro starts at roughly four times the entry price.

## What three years of back taxes actually costs

Because each tax year is a separate purchase, "one-time purchase" means one time per year. Using the listed prices:

- Three unfiled years at under 100 transactions each: 3 × $49 = **$147**
- Three unfiled years at under 1,000 transactions each: 3 × $99 = **$297**
- Three unfiled years at 3,000+ transactions each: at least 3 × $199 = **$597**

Those are arithmetic examples from published prices, not quotes. Revisions and re-downloads within a purchased year are free as long as you stay inside the tier, so recovering a missing cost basis later does not trigger a second charge for that year.

One planning note: you only need a report for a year in which you had taxable disposals. Earlier acquisitions can be imported to establish cost basis for assets sold in the year you are filing, and that does not require buying the earlier year's report.

## What the report contains and where it exports

The US output is the standard set: IRS Form 8949 as individual disposal rows or as a consolidated form with a detailed statement attached, Schedule D, Schedule 1, plus capital gains, income, positions, and audit trail CSVs. Cost basis methods include FIFO, LIFO, HIFO, and adjusted cost, and the platform flags missing cost basis and mismatched transfers.

Exports go to TurboTax Online, TurboTax Desktop, H&R Block Desktop, and TaxSlayer. TaxAct changed for the 2025 tax year: the gains and losses CSV upload is gone, and you enter totals manually from the summary Form 8949 PDF, split by source and by short-term versus long-term, then enter income separately.

For 2025, generating Form 8949 also asks whether each exchange issued a 1099-DA, expects to issue one, or issued one with or without cost basis. A 1099-DA dashboard lets you upload the exchange PDFs and compare them against CoinLedger's own numbers, and a corrected PDF replaces an earlier upload.

International coverage is thinner than the US coverage. The UK, Canada, Australia, and New Zealand have country-level outputs, and other countries get generic gains, income, and supporting reports rather than a local filing form. There is no published list of every supported country, so confirm yours before paying.

The free Data Tools CSV export is a transaction history, not a filing document. It leaves out gains and losses. Export it before closing an account, and include ignored transactions if you need them, since those are excluded by default.

Duplicate handling deserves a warning. CoinLedger flags records across accounts that match an existing transaction even when the exchange IDs differ. Skipping the duplicate keeps the existing record. If the two records are genuinely separate trades, skipping deletes real cost basis, so check flagged pairs against your exchange statements rather than accepting every match.

## When the refund actually applies

The pricing page advertises a 14 day money back guarantee. The Help Center article behind it sets three conditions that all have to be met: the request comes within 14 days of purchase, you have not downloaded any tax report, and support verifies a bug or product limitation that prevents an accurate report.

Missing transaction history and a change of mind are listed as non-refundable. Difficulty importing the report into third-party tax software is also listed as non-refundable. Read together, the badge on the pricing page is broader than the policy it points to, and the policy is the version that gets applied.

The practical sequence is to do the messy work in the free account: connect every exchange, add wallet addresses, fix duplicates, look at the gains preview, count your transactions, then pay. A purchase is not a refundable trial. 👉 [Start free and preview your report before you pay](https://coinledger.io/pricing?fpr=jvdnw8)

## Security and privacy: what is documented, and what is missing

Exchange connections use read-only API keys. CoinLedger's security page states that during API imports it requires read-only permissions and "never has access to your funds or your private keys." Coinbase and Gemini connect through OAuth, and that access can be revoked at any time. Wallets are added by public address, and the company's incident notice says it never collects recovery phrases. Card payments run through Stripe, and data in transit is encrypted.

The gaps are worth knowing before you upload years of trading history. There is no documented two-factor authentication built into the login itself. The workaround is signing in with Google or Coinbase and inheriting their 2FA, and enabling "Require SSO" disables password login and password resets. A security help article from October 2024 says passwords are hashed with PBKDF2-HMAC-SHA256 at 10,000 iterations, far below the 600,000 iterations OWASP currently recommends for that method, so it is fair to ask support whether that has been updated. Public pages describe encryption in transit but say nothing about encryption at rest, SOC 2, or penetration testing.

Two incidents are documented. In November 2025, an intrusion at Mixpanel, an analytics vendor, exported CoinLedger users' names where provided, email addresses, and approximate location. CoinLedger's notice dated November 21, 2025 said passwords, recovery phrases, and transaction data were not involved and did not state how many users were affected. In 2020, when the product was called CryptoTrader.Tax, an employee's support-platform account was compromised; CoinDesk reported in August 2020 that the files involved 1,082 unique email addresses, names, and some messages mentioning crypto income.

One more habit worth keeping: no tax tool needs your seed phrase. If any page or message asks for one, close it. 👉 [Connect exchanges read-only with a free CoinLedger account](https://coinledger.io/pricing?fpr=jvdnw8)

## What 83 Trustpilot reviews show

Trustpilot's page evaluates 83 reviews and summarizes the overall experience as overwhelmingly positive. Support is the recurring theme: reviewers describe the team as patient and quick on complicated cost basis problems, and the Done For You service gets named praise, with Jamie White and Yuri Shelepenko both called out by name.

The complaints are specific rather than vague. Some users say their requests went unanswered or that an agent gave no useful help. A few hit technical problems exporting reports into third-party tax software, and some could not permanently delete their accounts. One reviewer said the initial report showed capital gains far above expectations; after a follow-up, the team found a handful of transactions misclassified by a software bug, and total gains fell by roughly a third after the fix. A three-year customer said two earlier Expert Review rounds reported everything resolved when it was not, and only a later review with a named specialist settled it.

Eighty-three reviews is a small sample, and the page's displayed date does not match the dates on individual reviews, so treat this as a direction rather than a verdict. The pattern is consistent with the product: capable software, human cleanup sometimes required.

## Done For You and Expert Review, if the software is not enough

These are services, not plan upgrades. Done For You starts at $3,500, requires a custom quote first, and most reconciliations finish in three to four weeks. It includes full refunds if the work is not resolved. Expert Review is priced at $699 publicly, with an expedited option shown in-app at $1,199; it reviews data you have already imported and recommends fixes, without doing the importing or editing. Support runs on email and chat, with no phone line. After buying a report you can invite an accountant to review the data and generate reports, with revocable access and separate professional fees.

## How CoinLedger compares

The scores below come from one review site's editorial scoring, not from user surveys, so read them as one desk's ranking rather than an industry standard.

| Tool | Editorial score | Note |
| --- | --- | --- |
| CoinStats | 9.0 | Highest on that list |
| Koinly | 8.1 | Scored just above CoinLedger |
| CoinLedger | 8.0 | Ranked third among portfolio trackers |
| CoinTracker | 7.9 | Includes historical forms in its subscription model |
| CoinTracking | 7.8 | Last on that list |

For someone with several unfiled years, CoinTracker's inclusion of historical forms can be the better structural fit, provided you accept annual billing and stay inside its limits. CoinLedger's advantage in that situation is the free preview and per-year pricing, which suits a filer who needs one or two years and does not want a recurring subscription.

## FAQ

**Can I generate a report for the 2026 tax year?** The pricing page lists tax years 2010 through 2025, and no source reviewed here states that a 2026 report is available. Check the year selector inside your account before paying.

**Can I download anything on the free plan?** No. You can import, classify, reconcile, and preview the full report, but the download requires a paid tier, starting at $49.

**Can I regenerate a report after fixing an import?** Yes, as often as needed, as long as the tax year stays within the transaction allowance you bought.

**How do I request a refund?** Contact support within 14 days of purchase, before downloading any report, and be ready to describe the bug or product limitation that blocked an accurate report.

**Does it work outside the US?** There are country-level outputs for the UK, Canada, Australia, and New Zealand, and generic gains and income reports elsewhere. No complete country list is published.

**Is there a discount code?** CoinLedger's own pages do not advertise one. A code circulated as CRYPTOTAX10 for 10% off appears on coupon sites and a Reddit thread, and the coupon aggregator that lists it rates the chance of it working as low. If you try it, enter it at checkout and read the total before paying; the price shown at checkout is the one that counts.

## Which plan fits your year

Run the free import first, then match the count to a tier: a single year with fewer than 100 taxable transactions is Hobbyist at $49, anything between 100 and 1,000 is Investor at $99, and a year with more than 3,000 is Pro. If you are catching up on several years, multiply the per-year price before you commit, because every year is a separate purchase and the refund only covers 14 days and an undownloaded report.

Two checks before checkout: confirm the tax year you need appears in the selector, and confirm your billable transaction count using CoinLedger's own definition rather than your dashboard row count. 👉 [Pick the plan for the tax year you are filing](https://coinledger.io/pricing?fpr=jvdnw8)
