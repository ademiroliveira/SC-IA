# Onboarding Models: Progressive Protection vs. Side-by-Side Wallets — Self-Custody Investment Account

As of December 2, 2026 · Builds on [11, Account abstraction design brief](11-account-abstraction-design-brief.md), [12, Account abstraction deep dive](12-account-abstraction-deep-dive.md), [14, Experience opportunities and limits](14-account-abstraction-experience.md) and the [experience map](../strategy/06-experience-map.md)

This is desk research from public sources: help centers, vendor posts, press releases, a regulator's guidance, law-firm summaries and research. No product was used hands-on, and no user research was run. Each finding carries a source-type tag. Undated pages are marked "undated". Sources were read on December 2, 2026. The doc started from a broader desk report that was not published. Every claim kept here was re-checked against the text of the page cited. Claims that didn't hold up were dropped, and one was corrected (Zengo supports Solana).

Vocabulary follows the current terms: the user **defines** a **plan**, made of **rules**; **guardrails** are spending and exit limits.

**Why this doc.** Research 12 found that a synced passkey on its own doesn't meet C8 (recovery not tied to one Apple or Google account). This doc asks the next question. When a passkey or a Google or Apple sign-in creates the account, should protection grow on **one wallet** (model A)? Or should each key type be **a separate wallet shown side by side** (model B)? It also asks whether asking for the user's intent at signup helps.

## Bottom line

1. **Passkey wallets that sign onchain stay on EVM networks, so a five-network product ends up with wallets side by side.** Coinbase Wallet offers three wallet types in one app. The passkey smart wallet supports EVM networks only. The email or social-login wallet and the recovery-phrase wallet also support Solana and Bitcoin, and users switch between them [Help doc]. Research 11 §3.4 explains why: Bitcoin has no passkey verification, and Solana transactions still need Ed25519.
2. **The clearest side-by-side passkey wallet is being retired.** Trust Wallet's passkey smart wallet (Swift) ran alongside its standard seed-phrase wallet in the same app [Vendor]. It is now closed to new users because it added a step to wallet creation, and holders are told to move their assets to a standard seed-phrase wallet before it is retired [Help doc].
3. **Hiding a seed behind a sign-in is now common, and it keeps the seed exportable.** MetaMask creates the recovery phrase in the background behind a Google or Apple sign-in plus a password [Press]. Uniswap's in-app wallet is created with a passkey and lets users export a 24-word phrase at any time [Vendor]. Phantom's Google or Apple wallets can be exported to a recovery phrase [Help doc].
4. **Proposed direction (not decided): a hybrid that looks like model A.** A passkey or sign-in creates one wallet with a seed under it. Protection is added to that same wallet over time, and addresses don't change. Imported seeds and hardware wallets appear as separate entries in the custody map.
5. **Promotion-driven passkey adoption didn't hold.** Exodus reported about 675,000 Passkeys Wallets among 2.2 million monthly active users in May 2025, after a promotion [Filing]. A month later it reported 21,000 among 1.5 million [Press]. Funding, drop-off and lockout rates by onboarding model were not found on the pages checked.

## Onboarding patterns

"Inference" marks a reading not stated by a source.

| Pattern | How it works | Examples (verified) | Networks | Reading for this product |
| --- | --- | --- | --- | --- |
| 1. Seed first | A 12- or 24-word phrase is the backup from the start | Trust Wallet standard wallet (12 words, 100+ blockchains) [Help doc]; Coinbase recovery-phrase wallet [Help doc] | All five, depending on the wallet | **Inference:** the phrase arrives at the moment of least commitment |
| 2. Seed behind a sign-in or passkey | A seed is created and kept encrypted; a Google, Apple or Telegram sign-in, a passkey, a password or a PIN unlocks it; the seed can be exported | MetaMask social login [Press] [Help doc]; Phantom Google or Apple wallet [Help doc]; Uniswap in-app wallet [Vendor] | **Inference:** whatever the wallet derives from the seed, so all five are possible | **Fits:** one root secret; protection can grow without new addresses |
| 3. Passkey as onchain signer | The passkey signs for a smart contract wallet | Coinbase smart wallet [Help doc]; Trust Wallet Swift (retiring) [Help doc] | EVM only for Coinbase's smart wallet [Help doc] | An EVM add-on, not the root key (see 11 §3.4) |
| 4. MPC, no seed | Two key shares and threshold signing; recovery by email and 3D FaceLock | Zengo [Help doc] | Solana among 14 networks [Help doc]; also BTC, ETH and Base [Press] | No seed to export; recovery follows the vendor's design |
| 5. Multisig with a recoverer | Signers plus a recoverer who can take over after a delay | Safe [Help doc] | EVM | An upgrade path for larger balances, not a default |

### Who does what

- **Coinbase Wallet.** Three wallet types sit in one app: smart wallet (passkey), email or social login, and recovery phrase. Only the last two support Bitcoin and Solana [Help doc].
  - A smart wallet's recovery phrase creates a new onchain signer. It must be generated while the user still has the original passkey, and adding it costs a network fee once per network in use [Help doc].
  - Passkeys tied to one device (a Chrome profile, a hardware key, Windows Hello) are lost with that device [Help doc].
- **MetaMask.** Social login launched in August 2025. The recovery phrase is created in the background and retrieved with the same social account and password, and wallets can't be recovered if the password is lost [Press]. The backup is encrypted, and its key is split across several share holders so that no single party can rebuild the phrase [Help doc].
- **Phantom.** Google or Apple wallets used a four-digit PIN. After seven wrong attempts, the encrypted backup on that device is deleted [Help doc]. Phantom has since moved these wallets to a new system in which the Google or Apple account protects the wallet directly, and no PIN is used [Help doc]. A user who is logged out everywhere and loses the Google or Apple account can't recover the wallet [Help doc].
- **Uniswap.** The in-app wallet launched June 4, 2026. It is created with a passkey, Face ID or Touch ID, and the seed phrase can be exported from settings at any time [Vendor]. A backup login with Google, Apple or email can be added [Help doc].
- **Trust Wallet.**
  - Swift passkeys are stored in iCloud Keychain or Google Password Manager. Users keep access unless they also lose that iCloud or Google account, and deleting the passkey on Android loses the wallet for good [Vendor].
  - Swift is closed to new users and being retired. The help pages give different retirement dates, and holders are told to move their assets to a standard seed-phrase wallet [Help doc].
- **Safe.** A recoverer can take over a Safe after a delay that signers can use to reject the attempt. The default is 28 days, with 7, 14 or 56 days also offered [Help doc].
- **Exodus.** About 675,000 Passkeys Wallets among 2.2 million monthly active users at May 31, 2025. Exodus's chief executive said the figure benefited from a brief May promotion that wasn't expected to recur [Filing]. At June 30, 2025: 21,000 among 1.5 million [Press].

## Model A vs. model B

| | A: one wallet, protection grows | B: wallets side by side |
| --- | --- | --- |
| Seen in | MetaMask social login, Phantom, Uniswap in-app wallet (seed exportable later); Safe (recoverer added to the same account) | Coinbase Wallet (smart, social-login and recovery-phrase wallets); Trust Wallet (standard and Swift) |
| What goes wrong (from the pages checked) | A second secret that can't be recovered: MetaMask's password [Press], Phantom's PIN wipe [Help doc]. Losing the Google or Apple account when logged out everywhere [Help doc] | Network coverage differs by wallet type [Help doc]. Recovery differs by type, and Coinbase's passkey recovery has to be set up in advance [Help doc]. Retiring a type forces users to move funds [Help doc] |

**Decision matrix (proposed, not decided).** Scored 1 (poor) to 5 (strong). The scores are judgments drawn from the findings above. A′ is model A with the passkey or sign-in as a factor over a seed, not as the onchain signer.

| Criterion | A (passkey signs) | A′ (sign-in over seed) | B (side by side) | Hybrid (A′ + B for imports and hardware) |
| --- | --- | --- | --- | --- |
| Not a DeFi operator (C3) | 4 | 5 | 2 | 5 |
| Recovery clarity (C8, L4) | 2 | 4 | 2 | 4 |
| BTC and SOL coverage | 1 | 5 | 3 | 5 |
| Keys stay with the user (C2) | 3 | 4 | 3 | 4 |
| Fit with the custody map | 3 | 4 | 3 | 5 |
| **Total /25** | **13** | **22** | **13** | **23** |

**How to read it.** Model A with a passkey signer fails on Bitcoin and Solana, so "one wallet" quietly becomes two, which is what Coinbase shows. The hybrid edges out A′ because imported seeds and hardware are different key sources and need their own place in the custody map. The design work is to show protection as **a property of a wallet**: a protection card listing the sign-in, cloud backup, sharded backup and hardware, not new wallets.

**What this means for C8.** In line with 12, a passkey or a Google or Apple sign-in alone doesn't meet C8. Phantom's move to protection by the Google or Apple account alone is a current example [Help doc]. Under the hybrid, the sign-in is the *starting* protection. A second protection that doesn't depend on that platform (an exported seed, a sharded backup or hardware) becomes required above a balance threshold. Rehearsing it belongs to A9 and AA13.

## Intent at signup

- **No public test was found** showing that asking for intent at signup raises activation, funding or retention, in crypto or fintech.
- **Goals set after signup do help, in a savings app.** A Journal of Finance study (June 2024) randomly assigned users of a fintech savings app to a group that could set goals and a group that couldn't. Setting goals raised savings rates, without reducing saving outside the app, and helped those least likely to save. The authors point to monitoring and concreteness as the channels [Report].
- **How a goal is set matters.** A March 2026 university study of an Australian investment app found that setting a goal alone didn't guarantee engagement. Moderately challenging goals worked best, and very easy or very ambitious ones were less effective. The researchers recommend guided ranges at setup and goals that aren't "set and forget" [Press].

**Design response (proposed).** Intent should set **what the first screen asks for**, not the key setup:
- "Earn" → an earning preview
- "Receive" → address or QR, with the network preset
- "Store safely" → protection steps straight away
- Everyone gets the same underlying wallet.

Prompts to add protection come at first funding and at balance thresholds, and sooner for "store safely". Intent can be changed later and is re-read from behaviour. A protection progress view carries over the monitoring channel from the savings study. This sits beside A4: intent is a first step toward defining a plan, with guided ranges, not a substitute for one.

## Passkey and sign-in risks

| Risk | Evidence | Design response (proposed) |
| --- | --- | --- |
| Losing the Google or Apple account loses the wallet | Phantom: logged out everywhere plus a lost account means no recovery [Help doc]. Trust Wallet Swift: access depends on keeping the iCloud or Google account [Vendor]. See also 12 | Never sign-in-only above a balance threshold |
| A wallet type is retired | Trust Wallet Swift: closed to new users; holders must move assets [Help doc] | A seed underneath, exportable at any time; no key type without a migration plan |
| Passkeys tied to one device | Coinbase: Chrome-profile, hardware-key and Windows Hello passkeys are lost with the device [Help doc] | Detect the passkey type at creation and ask for a backup straight away if it isn't synced |
| Moving between Apple and Google devices | Coinbase recommends iCloud Keychain for Apple-only users, and 1Password or QR sign-in for mixed devices [Help doc] | Show where the passkey lives; offer recovery that works across platforms (sharded backup or export) |
| A forgotten second secret | MetaMask password unrecoverable [Press]; Phantom PIN wipe after seven attempts [Help doc] | Avoid a memorized second secret; if one is used, back it up too |
| The provider could move funds | FinCEN 2019: a multisig provider that only adds a second key is not a money transmitter; one that keeps total independent control, or also runs hosted wallets, is [Regulator] [Report] | No server component holds a share that can move funds; counsel review (research reading, not legal advice) |

## Gaps

- Funding, drop-off or retention by onboarding model: not found on the pages checked. Exodus's monthly figures are the only public adoption numbers found.
- Lockout or stranded-fund rates for passkey wallets: not found.
- Reports of failed Swift restores in October 2026 and a CHI 2025 figure on seed-phrase recognition appeared in the unpublished desk report. Neither could be confirmed on a primary page, so both were dropped.
- Rainbow's and Ledger's current onboarding: not covered.
- SEC or state guidance on passkey or MPC wallets in 2025–2026: not found. Only FinCEN's 2019 guidance was read.

## Research questions

These add to AA1 to AA14 ([11 §11](11-account-abstraction-design-brief.md#11-research-questions), [14](14-account-abstraction-experience.md#research-questions)).

| # | Question | Method | What it decides |
| --- | --- | --- | --- |
| OB1 | Do investors read "signed in with Face ID" or "signed in with Google" as self-custody or as a custodial account, and does it change willingness to fund? | Concept test | Onboarding framing (C2, A11) |
| OB2 | At what balance do people want a second-protection prompt, and which framing works? | Prototype with thresholds | The threshold for required protection (C8) |
| OB3 | Can people say which key controls which money under "one wallet, more protection" vs. "a second wallet"? | Tree test or card sort | Model A vs. B in the custody map |
| OB4 | How many in the target group use both Apple and Google devices or have switched, and how do they expect recovery to work? | Survey | Recovery across platforms |
| OB5 | Which intents do people name unprompted at signup, and how far does behaviour after 30 days drift from them? | Interviews plus a prototype diary | The intent step and its guided ranges |
| OB6 | Will people involve a trusted contact in a sharded backup? | Concept test | The share layout (extends A19) |
| OB7 | Does knowing a clear exit exists (export, move to hardware) raise willingness to fund? | Concept test | The exit flow at onboarding (C7) |
| OB8 | Does asking for intent raise funding within 7 days compared with asking nothing? | A/B test, once live | Keep or drop the intent step |

## Sources and confidence

Source-type tags: [Vendor], [Help doc], [Terms], [Filing], [Press], [Review], [Video], [User review], [Report], [Regulator]. All read on December 2, 2026.

**Wallets**

- [Coinbase Wallet: Supported assets and networks](https://help.coinbase.com/en/wallet/browser-extension/supported-networks-and-assets) [Help doc], undated: wallet types and their networks; smart wallets don't support Bitcoin or Solana.
- [Coinbase Wallet: Smart wallet](https://help.coinbase.com/en-sg/wallet/getting-started/smart-wallet) [Help doc], undated: one of several wallet types in one app; the wallet switcher.
- [Coinbase Wallet: Recover your smart wallet](https://help.coinbase.com/en/wallet/getting-started/smart-wallet-recovery) [Help doc], undated: recovery phrase as a new onchain signer; set up while the passkey works; network fee per network; device-bound passkeys.
- [Coinbase Wallet: Smart wallet passkeys](https://help.coinbase.com/en-sg/wallet/getting-started/smart-wallet-passkeys) [Help doc], undated: syncing across devices; recommended setups for mixed devices.
- [The Block: MetaMask introduces social login](https://www.theblock.co/news/ecosystems/2025-08-27-metamask-social-login-368400) [Press], August 27, 2025: phrase created in the background; no recovery without the password.
- [MetaMask: How does social login work?](https://support.metamask.io/configure/wallet/social-login/) [Help doc], undated: encrypted backup, split key, login providers.
- [Phantom: Create a new wallet with a Google or Apple account](https://help.phantom.com/hc/en-us/articles/32775281256851) [Help doc], undated: four-digit PIN; backup deleted after seven wrong attempts; one wallet per account.
- [Phantom: What if I lost access to my Apple or Google account?](https://help.phantom.com/hc/en-us/articles/46790484561555-What-if-I-lost-access-to-my-Apple-or-Google-account) [Help doc], undated: no recovery when logged out everywhere; exporting the recovery phrase.
- [Phantom: Why you no longer need a PIN to sign in](https://help.phantom.com/hc/en-us/articles/51798225254291) [Help doc], undated: migration to protection by the Google or Apple account.
- [Uniswap: In-app wallet and more UX improvements](https://blog.uniswap.org/in-app-wallet-and-more-UX-improvements) [Vendor], June 4, 2026: passkey creation; 24-word export at any time.
- [Uniswap: How do I create a Uniswap account with an in-app wallet?](https://support.uniswap.org/hc/en-us/articles/35522111260173) [Help doc], undated: backup login with Google, Apple or email.
- [Trust Wallet: Swift, understanding passkeys and recoverability](https://trustwallet.com/blog/company/trust-wallet-swift-understanding-passkeys-and-recoverability) [Vendor], undated: passkey storage; recovery through the iCloud or Google account.
- [Trust Wallet: Security and recoverability of Trust Wallet Swift](https://trustwallet.com/blog/security-recoverability-of-smart-wallets) [Vendor], undated: access lost with the cloud account; deleting the passkey on Android.
- [Trust Wallet: Trust Wallet vs. Trust Wallet Swift](https://trustwallet.com/uk/blog/guides/trust-wallet-vs-trust-wallet-swift) [Vendor], undated: both wallet types in one app.
- [Trust Wallet: Why can't I create a Swift Wallet?](https://support.trustwallet.com/en/articles/717100-why-can-t-i-create-a-swift-wallet) [Help doc], undated: closed to new users; reason; retirement; standard wallet with 12 words and 100+ blockchains.
- [Trust Wallet: How do I transfer assets out of my Swift Wallet?](https://support.trustwallet.com/en/articles/717102-how-do-i-transfer-assets-out-of-my-swift-wallet) [Help doc], undated: moving assets before retirement.
- [Safe: Account recovery with Safe{RecoveryHub}](https://help.safe.global/articles/9622260218-account-recovery-with-saferecoveryhub) [Help doc], last updated April 23, 2026: recoverer, delay options, default 28 days.
- [Solana: Wallet directory](https://solana.com/de/docs/intro/wallets) [Help doc], undated: Zengo's two-share MPC, SOL among 14 networks, email and 3D FaceLock recovery.
- [CoinStats: Zengo wallet explained](https://coinstats.app/news/cec63b2a74919a9723b429a21a5a6fc64c2e3626fb589246f21d66dfdaced450_Zengo-Wallet-explained-two-key-shares-replace-the-seed-phrase/) [Press], undated: the 14 networks listed in Zengo's help centre.
- [Exodus 8-K exhibit: May 2025 treasury update and monthly metrics](https://www.exodus.com/investors/sec-filings/all-sec-filings/content/0000950170-25-084134/exod-ex99_1.htm) [Filing], June 10, 2025: Passkeys Wallets in monthly active users; the chief executive's comment.
- [Exodus: June 2025 treasury update and monthly metrics](https://finviz.com/news/99588/exodus-movement-inc-june-2025-treasury-update-and-monthly-metrics) [Press], July 9, 2025: 21,000 Passkeys wallets among 1.5 million.

**Research**

- [Goal setting and saving in the FinTech era (Journal of Finance 79(3))](https://ideas.repec.org/a/bla/jfinan/v79y2024i3p1931-1976.html) [Report], June 2024: abstract only.
- [UTS: Goal-setting apps can backfire if goals are too easy, or too hard](https://www.uts.edu.au/news/2026/03/goal-setting-apps-can-backfire-if-goals-are-too-easy--or-too-hard) [Press], March 11, 2026: goal difficulty and engagement in an investment app.

**US regulation**

- [FinCEN: Application of FinCEN's regulations to certain business models involving convertible virtual currencies (FIN-2019-G001)](https://www.fincen.gov/sites/default/files/2019-05/FinCEN%20Guidance%20CVC%20FINAL%20508.pdf) [Regulator], issued May 9, 2019.
- [Jones Day: FinCEN consolidates guidance on virtual currencies](https://www.jonesday.com/en/insights/2019/06/fincen-consolidates-guidance) [Report], June 2019: multisig providers and total independent control.

**Confidence.** High for what help centers and filings say about their own products and figures. Medium for Zengo's network list, which comes from a directory and a press summary. Low for evidence about people: one savings study read at abstract level and one university press release, both outside crypto. Help pages change without notice; several of those cited are undated.
