# Web3 KOL spotlight: Adam Back (@adam3us) — the man who read the fine print

*2026-12-07 · post 3 of 3*

**Who he is:** Adam Back — CEO of Blockstream and the inventor of Hashcash, the proof-of-work system cited in the Bitcoin whitepaper. He has been building Bitcoin infrastructure since before Bitcoin existed, and on X he posts as **@adam3us**. In the week the whole market crashed on quantum fears, he became the most important voice pushing back.

**What he did this week:** on 2 December, as the NSA's post-quantum advisory sent the market into a panic, Back posted the correction that mattered most:

> "it's a reading comprehension mistake to infer that list relates to recent AI algorithmic research."

His point: the NSA advisory's elliptic-curve table dates to **October 2016** — it is a decade-old checklist for slow-moving government IT systems, not a new warning about Bitcoin. The agencies' own joint statement said recent advances "do not present an immediate and widespread threat to that cryptography." The market ignored him for three days — then OpenAI and Anthropic said the same thing, and BTC bounced 7% off its low.

**The other story this week:** Back also laid out Bitcoin's post-quantum plan. Bitcoin will **not** adopt NIST's lattice-based ML-DSA — instead it uses a hash-based SLH-DSA variant called **SHRINCS**, proposed by Blockstream Research and collaborators. A draft BIP (Bitcoin Improvement Proposal) for post-quantum signatures already exists, has been implemented on the Liquid sidechain and tested with hardware wallets, and Back has suggested a target of **January 2027** for draft specifications on post-quantum addresses. That put him in a public clash with investor Nic Carter on 4 December, who argued Bitcoin is moving too slowly while Ethereum, Solana and Zcash prepared earlier. Back's answer: Bitcoin isn't behind — it's leading the development work, and a botched cryptographic migration on a network securing this much value would be its own kind of catastrophe.

**Why it matters now:** this week's crash was, at its core, a reading-comprehension failure — a 2016 table misread as breaking news, amplified by rumours. Back is the person who actually read the document, and his correction is now the basis for the market's recovery. When the person who invented the proof-of-work Bitcoin runs on tells you the threat is theoretical and the fix is already being built, that carries more weight than a hundred panic posts.

**The lesson for builders:** Back's week is a study in doing the homework before reacting — read the primary source, check the dates, and know what your system actually uses before deciding it's broken. In a market that moves on headlines, the people who read the document win. And when you build, build conservatively: Bitcoin uses only two standard building blocks (SHA-256 and elliptic curves), nothing exotic — and its post-quantum plan follows the same rule, choosing the most conservative option available.

**One fact to remember:** Hashcash, the system Back invented in 1997 to fight email spam, is cited in Satoshi Nakamoto's Bitcoin whitepaper — the work he did a decade before Bitcoin is literally part of Bitcoin's foundation.

*Sources: BeInCrypto, 2–3 December 2026, reporting Back's post on X (@adam3us) on 2 December 2026; CoinShares interview with Back, December 2026; TradingView/Crypto Briefing, 5 December 2026, on the Carter–Back clash; CoinMag, December 2026, on SHRINCS.*

— Rs · @rsronihasan
