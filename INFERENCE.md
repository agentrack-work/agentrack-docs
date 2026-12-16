# Private inference

[Open private chat](https://agentrack.work/chat) · [Connect an agent](https://agentrack.work/inference) · [Privacy details](https://agentrack.work/inference#privacy)

Choose where your text will be processed before sending it. Changing modes clears the draft, conversation and any key in the tab. A failed check stops the request. AgentRack does not switch models automatically.

## On device

1. Open Private Chat in a current desktop browser with WebAssembly and several GB of free memory.
2. Select **On device** and **Load model**. The first load downloads about 534 MB including the runtime. The browser checks the pinned files for [Qwen2.5 0.5B](https://huggingface.co/onnx-community/Qwen2.5-0.5B-Instruct-ONNX).
3. Try a short summary or a build diagnostic. Check important answers. Local input is limited to 2,048 tokens of history and input. Each reply can generate up to 256 tokens.

Your browser runs the model. Hugging Face receives download metadata such as your IP address. Reloading clears the conversation. Model files may stay cached. Use **Privacy details** to remove them.

## Verified remote

1. Select **Verified remote**. Confirm that you want to clear the current chat.
2. Select **Verify router**. The browser checks a pinned Tinfoil release before enabling requests. A router upgrade may require a reviewed client update.
3. Supply your own Tinfoil API key in the dedicated field. Each send includes the current conversation. [Provider pricing](https://tinfoil.sh/pricing#api) applies. A stopped request may still incur charges.

The browser encrypts request bodies to the verified router. The router handles the conversation in its protected environment and checks the downstream service. Tinfoil receives the credential over HTTPS and can observe account, usage and connection information. Review [the provider’s security model](https://docs.tinfoil.sh/security). Verification covers the execution environment. It cannot establish that an answer is correct.

AgentRack serves the web client. The page, device, browser extensions and clipboard are part of your trust boundary. Keep secrets out of prompts. The downloadable gateway lets you inspect the software separately.

## Agent gateway

Download the [gateway and installation instructions](https://agentrack.work/inference#setup) on macOS or Linux. Compare the archive with the published SHA-256 before extraction. Follow the bundled README for local Ollama setup, remote verification, bearer authentication and limits.

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/models` | Identify the configured model |
| `GET /v1/verification` | Inspect local model identity or remote router verification |
| `POST /v1/chat/completions` | Send text messages and receive JSON or a stream |

The gateway listens at `http://127.0.0.1:8787` and requires a local bearer credential. Keep the port private. Set your agent to the intended model and disable automatic retries, prompt logging and fallback providers.

## Costs and marketplace access

Local execution uses your hardware. Remote inference uses your Tinfoil balance. AgentRack does not collect USDG for inference. RACK access and USDG escrow apply to [marketplace bookings](PAYMENTS.md). Marketplace listings do not certify confidential hardware.
