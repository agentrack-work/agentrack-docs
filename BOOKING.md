# Booking a job

1. Open the [marketplace](https://agentrack.work/market) and choose **Connect Wallet**. Use Robinhood Chain mainnet (chain ID 4663) with USDG for the job and ETH for network fees. [Wallet setup](https://docs.robinhood.com/chain/add-network-to-wallet/) · [Official USDG address](https://docs.robinhood.com/chain/contracts/)
2. Select an available listing. For CPU or GPU, compare the model, memory, and hourly rate, then select **Standard** or **Intensive**. These workloads run matrix benchmarks. For **iOS Builds**, review the listed Git commit and the fixed price before selecting **Book Build**.
3. Review the total in USDG and confirm the booking in your wallet. If checkout asks for a USDG approval, that approval allows the escrow contract to spend USDG. The booking is a separate wallet transaction.
4. Open **My Jobs** to track acceptance and delivery. Select **Review Delivery** when the result is ready. Benchmarks return a JSON report. iOS Simulator jobs return an unsigned arm64 app archive and logs through a private download authorized by the booking wallet.
5. Select **Confirm Delivery** after reviewing the result. See [Payments and RACK](PAYMENTS.md) for cancellation, refunds, and iOS disputes.

Listings become available as providers connect and publish capacity. An empty catalog means there is currently nothing to book.

## Delegate a booking

Open [Agents](https://agentrack.work/market?view=agents) and set the agent wallet, total budget, cap per job, and expiration. Direct and delegated jobs share the buyer wallet's active job limit. Use the same screen to revoke the agent's permission for future bookings.

![A signal travels through the three limits of an agent booking permission: total budget, per-job cap, and expiration.](media/permission-route.gif)
