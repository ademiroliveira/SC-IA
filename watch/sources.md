# Source entry points

Fetch these first, then search wider. Status: **ok** = loaded in round 2 (October 2026) or a later run; **untested** = not yet tried; **blocked** = do not use. Runs update a status when it changes.

## Direct threats (`direct-threats`)

| Player | Entry point | Status |
| --- | --- | --- |
| Robinhood Earn | https://robinhood.com/us/en/support/articles/crypto-earn/ | ok |
| Robinhood newsroom | https://robinhood.com/us/en/newsroom | ok (moved; /newsroom/ did not load directly on 2026-11-02) |
| Robinhood Strategies | https://robinhood.com/us/en/support/articles/about-strategies | ok |
| Robinhood Earn subsidy (Merkl) | https://merkl.xyz/case-studies/robinhood | ok |
| Coinbase USDC rewards | https://www.coinbase.com/usdc | ok |
| Coinbase One tiers and coverage | https://www.coinbase.com/one | ok |
| Coinbase Advisor | https://www.coinbase.com/advisor | ok |
| Coinbase Earn | https://www.coinbase.com/Earn | ok |
| Coinbase blog | https://www.coinbase.com/blog | ok (every post dated) |
| Coinbase for Agents | https://www.coinbase.com/nl/blog/coinbase-for-agents | ok |
| Coinbase Advisor Form CRS | https://reports.adviserinfo.sec.gov/crs/crs_342338.pdf | ok |
| Kraken DeFi Earn FAQ | https://support.kraken.com/articles/defi-earn-faq | ok |
| Kraken DeFi Earn overview | https://support.kraken.com/articles/what-is-defi-earn | ok |
| Kraken Firelight coverage | https://support.kraken.com/articles/firelight-coverage | ok |
| Kraken blog | https://blog.kraken.com/ | untested |
| Schwab press room | https://pressroom.aboutschwab.com/ | ok (individual releases load, 2026-11-01) |
| Fidelity Crypto help | https://www.fidelity.com/crypto/help/account-basics/getting-started | ok |

## Wallets and new entrants (`wallet-challengers`)

| Player | Entry point | Status |
| --- | --- | --- |
| MetaMask news | https://metamask.io/news | ok (most listing items undated; fetch the post to date it) |
| MetaMask Money Account help | https://support.metamask.com/trade/money-account | ok, undated (moved from support.metamask.io, 2026-11-23; loads at the new address, 2026-11-30) |
| MetaMask Money page | https://metamask.com/money | ok, undated (metamask.io/money redirects here, 2026-11-30) |
| MetaMask Agent Wallet | https://metamask.io/news/introducing-metamask-agent-wallet | ok |
| MetaMask Transaction Shield | https://support.metamask.io/manage-crypto/transactions/transaction-shield/ | ok |
| Veda blog (Money Account and Kraken vaults) | https://www.veda.tech/blog | ok (listing shows no post URLs) |
| Glider docs | https://docs.glider.fi/ | ok (site and terms pages returned only metadata) |
| Phantom Cash | https://phantom.com/cash | ok |
| Trust Wallet Stablecoin Earn | https://trustwallet.com/stablecoin-earn | ok |
| Ledger Wallet blog | https://www.ledger.com/blog | ok |
| Tether wallet | https://tether.io/news/tether-launches-tether-wallet/ | ok |

## Prices, naming and eligibility (`pricing-naming`)

| Topic | Entry point | Status |
| --- | --- | --- |
| Bitcoin ETF expense ratios | https://www.spark.money/tools/bitcoin-etf-expense-ratio-comparison | ok |
| Robinhood's vault (fees, realized rate) | https://tradingstrategy.ai/vaults/steakhouse-usdg | ok |
| Coinbase's USDC vault (fees) | https://tradingstrategy.ai/vaults/steakhouse-usdc-2 | ok |
| Casa pricing | https://casa.io/pricing | ok |
| Unchained pricing | https://unchained.com/pricing | ok |
| Nunchuk pricing | https://www.nunchuk.io/pricing | ok |
| Advertised vs realized yield | https://crystalintelligence.com/stablecoin/the-yield-youre-sold-and-the-yield-you-get/ | ok |

## Recovery and custody (`recovery-custody`, monthly)

| Player | Entry point | Status |
| --- | --- | --- |
| Robinhood Wallet FAQs | https://robinhood.com/us/en/support/articles/robinhood-wallet-faqs/ | ok |
| Coinbase smart wallet recovery | https://help.coinbase.com/en/wallet/getting-started/smart-wallet-recovery | ok |
| Kraken lost device | https://support.kraken.com/in/articles/my-device-was-lost-or-stolen-kraken-wallet | ok |
| Casa help | https://support.casa.io/knowledge | untested (health-check article loaded) |
| Bitkey help | https://support.bitkey.world/hc/en-us | untested (Delay and Notify article loaded) |
| Unchained help | https://help.unchained.com/ | untested (key-check article loaded) |
| Safe help | https://help.safe.global/ | untested (RecoveryHub article loaded) |

## Regulation and reports (`reports-regulation`, monthly; weekly via the signal report)

| Topic | Entry point | Status |
| --- | --- | --- |
| Weekly signal report | `weekly-signals` repo under the same GitHub owner as this one (`signals/`) | ok (clone, read-only) |
| Federal Register | https://www.federalregister.gov/ | untested here (the signal report uses its API) |
| OCC in the Federal Register (use for the OCC) | https://www.federalregister.gov/agencies/comptroller-of-the-currency · API: https://www.federalregister.gov/api/v1/documents.json?conditions[agencies][]=comptroller-of-the-currency&order=newest&per_page=20 | ok (both loaded 2026-10-21, dated newest first) |
| SEC newsroom | https://www.sec.gov/newsroom | ok |
| OCC news releases | https://www.occ.gov/news-issuances/news-releases/ | blocked (404 on 2026-10-21; newsroom index has navigation only; index-news-releases.html also failed). Individual release pages such as nr-occ-2026-92.html load (2026-10-26) |
| Federal Reserve press releases | https://www.federalreserve.gov/newsevents/pressreleases.htm · feed: https://www.federalreserve.gov/feeds/press_all.xml | HTML index renders no listing; RSS feed ok with dates (2026-11-30) |
| Fed GENIUS Act proposal (R-1899) | https://govinfo.gov/content/pkg/FR-2026-09-29/html/2026-19860.htm | ok (long page; read with offset) |

## Voice of the user (`voice-of-user`, monthly)

| Source | Entry point | Status |
| --- | --- | --- |
| Trustpilot | https://www.trustpilot.com/review/metamask.io · /kraken.com · /coinbase.com | ok |
| Google Play | https://play.google.com/store/apps/details?id=com.robinhood.gateway&hl=en_US · id=io.metamask | ok |
| App Store (Robinhood Wallet) | — | blocked (failed to load) |
| Reddit | all subreddits | blocked |
| Bogleheads.org | thread pages | blocked (titles only) |
| YouTube | — | titles and descriptions only; never imply a video was watched |
