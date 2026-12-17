# LANslide

**Open-source verifiable voting with instant results.**

LANslide is a portable, air-gapped voting system that runs on a Raspberry Pi and a WiFi router. No voting machines, no vendor lock-in, no internet required during voting.

## What It Is

- **Portable** — everything fits in a carrying case. Set up in 10 minutes.
- **Air-gapped** — runs on its own private WiFi network. Votes never touch the internet.
- **Verifiable** — every vote gets a cryptographic fingerprint sealed to a public blockchain. Anyone can audit, forever.
- **Affordable** — $150 per location vs $3,500+ per unit for proprietary machines.

## Three Modes

| Mode | Description |
|------|-------------|
| **Cloud** | Run elections online through any browser |
| **Voting LAN** | Fully air-gapped via Raspberry Pi + WiFi router |
| **Hybrid** | Combine cloud reach with air-gapped security |

## How Voting Works

1. Show up at the polling location
2. Verify identity (city's existing process)
3. Receive a card with a QR code
4. Scan the QR on your phone — no app needed
5. Rank your choices by dragging them into order
6. Submit — done in under 2 minutes. Keep your card as a receipt.

## Verification & Transparency

Every LANslide election is designed to be publicly verifiable. We provide free hosting for election data at [lanslide.us](https://lanslide.us) — voters can look up their receipt hash, download the full dataset, and run the count themselves.

Organizers can also publish results to their own servers. The data format is standardized — the more mirrors, the more trust.

**We strongly encourage all organizers to publish their election data publicly.** The entire point of verifiable voting is that anyone can check the results. If voters can't verify their receipts, the system isn't working as intended.

*An election that can't be verified is just a black box with extra steps.*

## Website

[lanslide.us](https://lanslide.us)

## License

[MIT](LICENSE)

---

Built by the creator of [rankedchoices.com](https://rankedchoices.com).
