# AgentRack

[![A compute tray extends from a dark rack along phosphor-green rails.](media/agentrack-cover.webp)](https://agentrack.work/)

AgentRack is a compute marketplace on Robinhood Chain. Providers can list CPU and GPU capacity or offer iOS Simulator builds on Apple Silicon. Buyers can book available listings directly or delegate bookings to an agent within a spending limit. Jobs are paid in USDG through escrow.

- [Official website](https://agentrack.work/)
- [Compute marketplace](https://agentrack.work/market)
- [Provider setup](https://agentrack.work/market?view=providers)
- [Project updates](https://x.com/AgentRack_work)
- [Changelog](CHANGELOG.md)

## Guides

| Guide | What it covers |
| --- | --- |
| [Booking a job](BOOKING.md) | Connect a wallet, choose a workload, and review the result. |
| [Listing hardware](PROVIDERS.md) | Set up a CPU, NVIDIA GPU, or Apple Silicon provider. |
| [Payments and RACK](PAYMENTS.md) | Understand USDG escrow, refunds, disputes, and holder access. |

<details>
<summary>Watch the booking lifecycle</summary>

![Animation of a USDG payment moving through reservation, escrow, and settlement after delivery.](media/payment-route.gif)

</details>

## On-chain deployment

| Contract | Robinhood Chain (4663) |
| --- | --- |
| RACK token | [`0x211a574ea865356938c43ccdaacafbc197bb8e5a`](https://robinhoodchain.blockscout.com/token/0x211a574ea865356938c43ccdaacafbc197bb8e5a) |
| AgentRack escrow | [`0x01f1AD1C0c8292c1585fC62965c7574F635609Cd`](https://robinhoodchain.blockscout.com/address/0x01f1AD1C0c8292c1585fC62965c7574F635609Cd) |

The [RACK page](https://agentrack.work/#rack-token) explains holder access. The marketplace shows the current minimum balance and available listings.
