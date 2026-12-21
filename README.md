# launchleak-fourmeme
Creator linkage-risk auditor for Four.meme launches on BNB Chain — BNB Privacy Hackathon


Live demo: https://kavili-prog.github.io/launchleak-fourmeme/

## Why this, why now
Most Four.meme privacy entries hide order flow (sealed bids, anti-snipe). LaunchLeak attacks the leak they ignore: creator linkage. A reused creator address, a same-hour funding transfer from a known main wallet, personal socials, reused token art, or cashing creator proceeds into a known wallet can connect a launch to a person with nothing but a block explorer.

## What it does
1. Reads live BNB Chain facts for the creator address via public RPC (nonce, balance, EOA vs contract). No wallet connection, no keys, no transactions.
2. Scores five self-reported linkage signals: address reuse, funding trail, social linkage, image/EXIF reuse, cash-out path.
3. Returns a 0-100 risk band with a concrete fix for every signal that fired.

## Threat model
- Observer: anyone with a block explorer and the creator public socials. No privileged access assumed.
- Goal: link a launch to a person, or to the creator other launches.
- In scope: on-chain history, funding timing/amounts, address reuse, public socials, image metadata, proceeds path.
- Out of scope: network metadata, exchange KYC records, Four.meme internal data.
- Honesty: labelled prototype/simulation of the audit workflow; on-chain reads are real. A low score means fewer obvious signals, not anonymity. Not a mixer.

## Judging map (Four.meme track)
- Privacy innovation 30: shifts focus from order-flow hiding to creator linkage, the unaddressed leak.
- Threat model 30: explicit observer, goal, scope and limits above and in-app.
- BNB/Four.meme relevance 20: built for Four.meme creator wallets on BNB Chain, live RPC reads.
- Demo 10: one-click audit on the live site, works with any address.
- Feasibility 10: single static file, no backend, no keys; Four.meme could embed this check in the launch flow.

## 60-second video script
0-10s: Sealed bids hide your orders. They do not hide who launched. 10-25s: paste a busy creator address, run audit, show HIGH band and live tx count. 25-45s: walk the fix list: fresh address, fund early from unrelated source, fresh socials, strip EXIF, separate proceeds wallet. 45-60s: re-run with clean answers, LOW band; close: LaunchLeak, pre-flight privacy for Four.meme creators.
