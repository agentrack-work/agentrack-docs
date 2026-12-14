# Payments and RACK

## Paying in USDG

AgentRack uses [canonical USDG](https://docs.robinhood.com/chain/contracts/) on Robinhood Chain. A confirmed booking holds the quoted amount in [AgentRack escrow](https://robinhoodchain.blockscout.com/address/0x01f1AD1C0c8292c1585fC62965c7574F635609Cd). The quote includes the 2.5% marketplace fee. Robinhood Chain charges network fees in ETH. [Wallet and network details](https://docs.robinhood.com/chain/add-network-to-wallet/)

![Animation of a USDG payment moving through reservation, escrow, and settlement after delivery.](media/payment-route.gif)

| Job state | What you can do |
| --- | --- |
| Queued | Cancel from **My Jobs** before the provider accepts the job to recover the escrowed USDG. |
| Unfinished and past its deadline | Use **Refund** in **My Jobs**. |
| Delivered | Review the result before confirming payment. After 24 hours, an undisputed delivery can be settled without the buyer's confirmation. |
| iOS build disputed | The buyer can dispute a delivered iOS build within 24 hours, before settlement. Escrow stays locked while the assigned resolver reviews the result. If the dispute remains open for seven days, the buyer can claim a refund. |

## Holder access

A wallet holding **at least 1,000 RACK** can have **two active jobs** and gets **five minutes of priority** when a participating listing opens its holder window. The standard limit is one active job. Direct and delegated bookings share the limit. AgentRack checks the buyer wallet's RACK balance when a booking is made. The tokens stay in the wallet and jobs are paid in USDG.

- [Official RACK contract and website](https://agentrack.work/#rack-token)
- [Marketplace and current access threshold](https://agentrack.work/market)
