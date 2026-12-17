# Changelog

Public changes to AgentRack inference, marketplace, contracts and documentation.

## December 17, 2026 · Blind Batch

- [Blind Batch](https://agentrack.work/batch) lets you lock a template before adding private rows. The browser can fill up to 100 messages without another model request.
- Start with a GPU reservation, iOS build, agent report or custom message. Preview the model input, edit the template and verify its fields.
- [Save a reusable offline kit](INFERENCE.md#blind-batch) or export filled messages as text or JSON. No messages are sent automatically.

## December 16, 2026 · Gateway 1.5.1

- **Connection checks** now show the model an example of the expected answer. This fixes false failures when small models added an explanation to the test code. Each check still requires the exact fresh code in a single response.
- Existing Mac profiles continue to work. The check uses synthetic text. Owner-managed Macs still require trust in the administrator. Independent Confidential access remains closed.

## December 16, 2026 · Gateway 1.5.0

- **Mac setup** verifies a reviewed model tag, manifest SHA-256, storage and layer contents before creating a profile. Existing profiles remain usable.
- **Local agent requests** accept non-streaming JSON on standard input, verify the model and share the Mac app’s request limit. A private socket keeps the local credential out of command arguments.
- **Local completions** request direct answers to preserve the reply budget on models that support thinking controls.
- **Model checks** list cached models with storage estimates. Eight synthetic requests measure task accuracy and response times before an optional, confirmed model switch. Existing model policies require review after a switch.
- **Session controls** let you end Mac Chat without disconnecting your agents. The Mac checks an agent’s access again before releasing a reply. Revoke its SSH access separately.
- **Provider download** includes the community CPU, NVIDIA and iOS runners. A new release check rejects private operator configuration and personal archive metadata.
- **Mac Chat** runs a local conversation with your installed model and supports optional encrypted backups. The launcher includes a read-only diagnostic command and stops the runtime if disk space drops below 2.5 GiB.
- **Agent API** supports validated JSON objects and strict flat schemas on direct routes. Incomplete structured responses fail before delivery.
- **Your Mac** adds an operator-controlled node, per-agent keys and an authenticated, encrypted request path. The Mac administrator remains trusted.
- **AgentRack Confidential** adds direct discovery of customer-approved CPU nodes and verification of AMD SEV-SNP evidence before sending a prompt. No production image or public node has qualified.
- The gateway can install without the optional Tinfoil SDK. Verified remote browser chat still uses Tinfoil. Native inference billing remains disabled. [Processing boundaries](INFERENCE.md#direct-inference-in-gateway-150)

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
