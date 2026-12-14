# Listing hardware

Open [Providers](https://agentrack.work/market?view=providers) and download the **Provider Worker**. Use a dedicated provider wallet funded with ETH on Robinhood Chain for registration and job transactions. The same wallet receives USDG payouts.

![Forest-green technical illustration of a rack server and a compact desktop on a provider's workbench.](media/provider-workbench.webp)

## CPU or NVIDIA GPU

Install Node.js 22 or newer and a local Docker Engine. NVIDIA hosts need Linux x86-64, a compatible driver, and the NVIDIA Container Toolkit. From the extracted provider package:

```sh
npm ci
mkdir -p .agentrack
curl --fail --silent --show-error https://agentrack.work/api/deployment -o .agentrack/provider-deployment.json
(umask 077 && touch .agentrack/provider.env)
chmod 600 .agentrack/provider.env
npm run provider -- cpu --check
```

Use the configuration fields in the package README to set the deployment path, results URL, region, hourly rate in USDG, and provider wallet key in your local `.agentrack/provider.env`. Run `npm run provider -- cpu` to list a CPU. On an NVIDIA host, use `npm run provider -- cuda --check` and `npm run provider -- cuda`.

Keep the worker running while the listing accepts bookings. Press **Ctrl+C** to pause it. If the worker disconnects, the listing's lease expires within three minutes of its last successful renewal. Save the printed listing ID as `WORKER_LISTING` in the local configuration to reuse that listing.

## Apple Silicon

Use a dedicated standard macOS build account with Xcode, the iOS Simulator SDK, and native arm64 Node.js. Follow the setup in the provider package for the restricted SSH connection between the controller and the Mac. Keep the signing key on the controller and outside the build account.

Review the repository, build phases, and dependencies before approving a commit. Configure the Git commit, root-level Xcode project, and shared scheme, then set the fixed USDG price. Run `npm run provider -- ios --check` before starting the iOS worker. Each listing is tied to one approved commit and builds for the arm64 iOS Simulator.
