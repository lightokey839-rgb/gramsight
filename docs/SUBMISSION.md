# DoraHacks submission draft (Heads Up: Even Realities Hackathon)

Draft only. The user reviews and submits it. Facts here must match the README and the demo video.

**Project name:** Gramsight

**One line:** An AI wallet assistant for Telegram on your G2 glasses. It checks who you're paying before you pay, without touching your phone.

**Tracks:** Crypto & DeFi (Gram Wallet on TON, testnet) + AI Assistants & Work (OpenRouter; Claude optional). Also for Best Telegram integration. The organizers confirmed on 26 Nov that two tracks are allowed and that Telegram is fine on top of any track.

**What it does that Even AI can't:** Even AI answers questions; Gramsight acts inside your own Telegram account and wallet: it checks whether an address really belongs to the person who sent it, blocks lookalikes, and pays on testnet only after your tap.

## Problem

People share and paste crypto addresses in Telegram chats all day. Two things go wrong:

- **Scams.** Address-poisoning scams send you an address that starts and ends like one you trust, hoping you copy it. We saw it live: 24 seconds after our testnet wallet was funded, an unknown account sent it dust with a "get 300 TON" lure.
- **Mistakes.** Sending the wrong chain's address, or the wrong person's.

Checking all this means unlocking your phone, opening several apps and squinting at 48 characters.

## Who it is for

Telegram users who pay and get paid in crypto: freelancers, traders, friends splitting a bill, communities. They want a quick, trustworthy check at a glance.

## How it works

1. **Someone asks for your address.** The glasses show who asked and what they asked. You say "can u send Ada my sol addy", check the card (chat, "Solana main", the start, middle and end of the address) and tap. Gramsight replies from your own Telegram account. The address comes from your owner-only vault bot; the AI never writes an address.
2. **Someone sends you an address.** Gramsight checks it in layers:
   - the Gram Wallet on the sender's own Telegram profile;
   - your saved contacts;
   - lookalikes of anything you trust, including addresses you've paid;
   - tonapi scam reports.

   The glasses show one verdict ("Matches their Telegram wallet", "Lookalike of contact Ada", "New address, be careful") plus a one-line AI explanation. A blocked address can never be paid.
3. **You pay.** Say "send 1 Gram". A small payment to a verified address goes out with one tap, from a testnet-only payer. A larger payment, a new address, or "not their wallet" goes to your own wallet app through TON Connect: you approve on your phone, and Gramsight holds no key.

   **Status:** the TON Connect path is built and tested up to the pairing request (real pairing links and QR codes, hosted manifest). A live wallet approval wasn't completed in build week: our testnet wallet lived in Gram Wallet's web version, which can't take a pairing link from a desktop page (see FEATURE-REQUESTS). Without a paired wallet, a risky payment needs a spoken "confirm" plus a tap, within the same limits.

Built on: Even Hub SDK (G2), Telegram TDLib and Bot API, TON (W5 wallet, TON Connect, tonapi), OpenRouter, Groq Whisper (speech-to-text).

## Safety

- **No keys on the glasses or in the AI.** The AI only classifies what you said and explains verdicts; it never sees an address.
- **Chat text is untrusted.** Nothing in a message can start an action. Every send needs your voice command plus a tap.
- **Limits in code.**
  - Payments are capped per payment and per day.
  - One tap sends at most once, and nothing is ever retried.
- **Testnet only, no real funds.** On mainnet, payments are approved in your own Gram Wallet through TON Connect.

## Path to launch in Even Hub

Today the glasses app runs from the Even Hub dev server against a backend on your own computer (it listens on 127.0.0.1 only). Next steps to ship it in Even Hub:

1. Package the glasses app as an Even Hub `.ehpk` with its own package id.
2. Run the backend as a small hosted service per user, paired once from the phone page, so the glasses work away from your computer.
3. Switch the network from testnet to mainnet. Payments then go only through your own Gram Wallet via TON Connect, so Gramsight still holds no key that can move your funds.

## Feature requests

1. **Telegram:** wallet lookups through the client API. `getAddressTonWallet` and `getUserTonWalletAddresses` return `WALLET_UNAVAILABLE` for us (`can_use_ton_wallet = false`), so "whose wallet is this address?" can't be answered.
2. **Telegram:** `ton_wallet_card` in groups. The Bot API only returns it for private chats, but most address sharing happens in groups.
3. **TON Connect:** pairing a web wallet from a desktop browser. Gram Wallet web (wallet.ton.org) can't take a pairing link; Keeper Web can.
4. **Even Hub:** a one-line background status or badge for apps that aren't on screen (for example "1 request waiting"), with no pop-ups.
5. **Even Hub:** a wallet approval step on the glasses. Show the amount, recipient fingerprint and verdict, confirm with the ring, then hand off to the paired wallet to sign.

Details: [docs/FEATURE-REQUESTS.md](https://github.com/lightokey839-rgb/gramsight/blob/main/docs/FEATURE-REQUESTS.md)

## Links

- Repo: https://github.com/lightokey839-rgb/gramsight
- Demo video: https://youtu.be/gD9Gogny-2c
- Live payment proof (TON testnet): the 1 Gram sent from the glasses in the demo, "Gramsight testnet payment", https://testnet.tonviewer.com/0QDFNkha4el60EnN_1CO813EcRLDLjsInqkvIIZzw-4fmull
