# Changelog

Public changes to AgentRack inference, marketplace, contracts and documentation.

## December 15, 2026

- **[Private Chat](https://agentrack.work/chat)** runs a small text model in the browser. A separate mode verifies a pinned Tinfoil router before sending encrypted messages with the customer’s own API key. Changing modes clears the conversation.
- **[Agent API](https://agentrack.work/inference)** provides a downloadable gateway with authenticated, OpenAI-compatible text completions on the agent’s computer. It supports JSON and streaming. Local and verified modes use separate model IDs.
- **[Privacy guide](INFERENCE.md)** documents model downloads, verification, billing and limits. USDG escrow and RACK benefits continue to apply to marketplace bookings.

## December 14, 2026

- **iOS Builds.** Enabled the marketplace category for fixed-price iOS Simulator builds on Apple Silicon. Each listing is tied to a reviewed Git commit. The buyer can verify the receipt and download the unsigned simulator app and logs privately. The escrow supports disputes for delivered iOS builds. [Booking guide](BOOKING.md) · [On-chain activation](https://robinhoodchain.blockscout.com/tx/0x11d8992b04ffccdc1e0ad5568c7c1216bfcec0afc1d0e67358c3ba5cee4c7baa)
- **RACK holder access.** Enabled two active jobs per buyer wallet with at least 1,000 RACK and a five-minute priority window on participating listings. The website now shows the official RACK address and the marketplace reads the threshold from the escrow contract. Job payments use USDG. [Payments and RACK](PAYMENTS.md) · [On-chain activation](https://robinhoodchain.blockscout.com/tx/0x98e034bb40136f7c180227b38ae956a69ab1c7ef7bd8ce965a94681d114a2afa)
- **Provider setup.** Updated the worker download so providers create their private configuration on their own machine. [Provider guide](PROVIDERS.md)
- **Public documentation.** Published the guides for booking, listing hardware, and payments, with original illustrations and animated diagrams.

## December 13, 2026

- **Robinhood Chain mainnet.** Connected the marketplace to its mainnet escrow on chain 4663. Bookings use canonical USDG, and the escrow requires a signed delivery receipt before accepting a result. [Deployment transaction](https://robinhoodchain.blockscout.com/tx/0xd2c78f06344536befc229e1a21f9516320a8b18087d931bf7f22b4d098e44f51) · [Marketplace](https://agentrack.work/market)
- **CPU and GPU providers.** Made the provider worker available for CPU and NVIDIA GPU benchmarks. Providers publish their hardware, region, and hourly rate. Bookings depend on listings being available. [Provider guide](PROVIDERS.md)
