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

## Blind Batch

[Open Blind Batch](https://agentrack.work/batch) to personalize up to 100 messages from one template. The model finishes before you enter your rows.

1. Choose a GPU reservation, iOS build, agent report or custom message. Use a starter, edit it or open **Draft with AI**. **What the model sees** shows the exact messages. They come from fixed choices. The editor, spreadsheet and chat history stay out of the request.
2. **On device** uses Qwen2.5 0.5B for a closing line. The starter keeps the fields intact. **Verified remote** requests a full draft from GPT-OSS 120B using your Tinfoil key and selected tone. The model download and provider costs described above apply. Invalid drafts leave the previous template in place.
3. Review the wording. Keep each field exactly once, including both braces. Select **Lock template**. The worker stops and the key field clears. The next step runs in an isolated browser frame with network requests blocked by its content security policy.
4. Select **Try sample rows** or paste tab-separated cells or CSV in the displayed order. An exact header is optional. Select **Fill messages**, review the results and save plain text or JSON. Nothing is delivered automatically.

Try these sample rows with the GPU reservation template.

```csv
name,gpu,duration,total
Sam,RTX 4090,45 minutes,0.60 USDG
Avery,H100,2 hours,5.40 USDG
```

The tool does not check inventory, quote prices, book compute or transfer funds. Each batch accepts 1–100 data rows, up to 256 characters per cell and 128 KiB of input. Use one record per line. JSON exports use the format `agentrack-batch-v1` with a `messages` array in input order.

**Save offline kit** downloads an HTML file with the locked template and local filling tool. Open it offline in a trusted browser with JavaScript enabled. Keep private details out of the template itself. The kit omits pasted rows, filled results and the API key field. Separate text and JSON exports contain the filled values in plain text. Clearing rows does not erase files or clipboard data. Browser extensions and anyone with access to your device may see your data.

## Agent gateway

Download the [gateway and installation instructions](https://agentrack.work/inference#setup) on macOS or Linux. Compare the archive with the published SHA-256 before extraction. Follow the bundled README for local Ollama setup, remote verification, bearer authentication and limits.

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/models` | Identify the configured model |
| `GET /v1/verification` | Inspect local model identity or remote router verification |
| `POST /v1/chat/completions` | Send text messages and receive JSON or a stream |

The standalone gateway listens at `http://127.0.0.1:8787` and requires a local bearer credential. Keep the port private. Set your agent to the intended model and disable automatic retries, prompt logging and fallback providers.

## Direct inference in gateway 1.5.1

The [downloadable gateway](https://agentrack.work/downloads/agentrack-inference.tar.gz) supports the direct routes below. Browser chat offers on-device and verified remote modes. Check the release version and checksum before installing. Follow the included guide for setup and access management.

| Mode | Agent model | Who can see the text |
| --- | --- | --- |
| Your Mac | `agentrack-owned` | The authorized agent, the enrolled Mac and anyone with sufficient access to that Mac |
| AgentRack Confidential | `agentrack-confidential` | The authorized agent and the selected guest workload, subject to the hardware, reviewed boot chain and client trust assumptions |

### Mac Chat and API

On a Mac, keep at least 4 GiB plus the model size free on both the startup and temporary disks. Separate volumes may need extra space for a copy. Run the included diagnostic before starting.

Check the gateway download against SHA-256 `67347095c3e1b39308eee42a98e0b7ed965bee14ef31d935078e8ae5e0cf74af`. Install a trusted Ollama text model separately. Use a supported stable Node.js release. We tested 24.24.0. Disable Node debug logging. Run these commands in the extracted gateway folder.

This example pins the [Qwen2.5 1.5B release](https://ollama.com/library/qwen2.5:1.5b) tested with this gateway. If needed, run `ollama pull qwen2.5:1.5b` first. This optional model download contacts the registry and uses about 986 MB. The model can make mistakes, including arithmetic and event ordering. For a different model, change both the tag and the independently verified 64-character lowercase SHA-256. If the registry tag changes, setup stops. Review the new release before accepting a different digest.

```sh
npm ci --omit=optional --ignore-scripts --no-audit --no-fund
npm run --silent inference:mac -- models
TAG='qwen2.5:1.5b'
PIN='65ec06548149b04c096a120e4a6da9d4017ea809c91734ea5631e89f96ddc57b'
npm run inference:mac -- setup "$TAG" "$PIN" &&
npm run inference:mac -- doctor
```

Run setup once. It verifies the manifest and layers before saving a new profile. After the doctor passes, launch with `npm run inference:mac -- chat`. Keep the terminal open and press Control+C to stop. For another session, use only the chat command. The launcher opens a local browser tab with a single-use invitation. An invitation expires in 60 seconds and session access lasts up to 30 minutes. Reloading loses the chat. Run `npm run inference:mac -- open` from another terminal to open a fresh session.

Use **Encrypted backup** in session details to save completed messages to a local `.rack` file. Choose a unique passphrase and a location outside cloud sync. AgentRack cannot recover the passphrase. Restoring takes place in your browser. Review the history before sending another message. Clear chat does not delete downloaded files.

An agent can connect to `http://127.0.0.1:18787/v1` using the session credential stored in `~/.agentrack/mac/session.key`. The API and chat share a default limit of ten requests per launch. The gateway supports non-streaming `response_format` requests with `json_object` and a strict subset of `json_schema` for local, owned and confidential processing. See `docs/structured-output.md` inside the package. Check the content of every response before authorizing an action.

### Send a request from this Mac

While the combined launcher is running, open a second terminal in the gateway directory under the same trusted user account. This synthetic example uses one request.

```sh
node scripts/inference/mac.mjs request <<'JSON'
{
  "model": "agentrack-owned",
  "messages": [
    {"role": "user", "content": "Return only the ticket code. Ticket code is F-409."}
  ],
  "temperature": 0,
  "max_tokens": 64
}
JSON
```

The command reads one non-streaming JSON object from standard input and writes one OpenAI-compatible completion to standard output. For private prompts, pipe data directly from the agent. Shell commands, terminal output, redirected files and agent logs can outlive a session. Avoid placing private text in a command, script or shell history.

The client checks the owner-only Unix socket and credential, verifies the signed Mac session against the configured model and digest, then sends the request through the same local gateway. It requires a completed answer. Invalid input, a mismatched pin, an expired session, a busy gateway, an exhausted limit and a truncated answer produce a nonzero exit with no completion. It never retries a prompt or falls back to a TCP endpoint. The terminal client, chat and combined API share the same attempt limit. Protect the entire OS account. A process running as you can access that account's credentials.

### Local model checks

After setup, stop the Mac host. Run the following commands in the gateway directory. Select a trusted installed tag with enough free space. Review its full SHA-256 independently, then replace both example values.

```sh
npm run --silent inference:mac -- models
TAG='qwen2.5:1.5b'
PIN='replace-with-the-reviewed-manifest-sha256'
npm run --silent inference:mac -- evaluate "$TAG" "$PIN"
```

The evaluation uses eight fixed synthetic tasks and temporary identities on your Mac. The JSON report shows each outcome, latency in milliseconds and the selected manifest digest. It excludes answers and personal chat history. Use the results to investigate failures. Even a perfect score cannot certify a model’s accuracy on new work.

To change the pinned model, run `npm run inference:mac -- switch-model "$TAG" "$PIN" --confirm`. Run the doctor again and distribute the updated public policy through an authenticated channel. The signing identity and access list stay in place. Existing agents will refuse the changed model until they adopt its new pin.

In Mac Chat, choose **End session** and **End and clear** to revoke the tab without stopping the API. Clipboard copies and saved backups remain. To remove a remote agent, use the bundled revocation command, close its tunnel and revoke SSH access separately. New grants require a stopped host.

### Trust boundaries

**Your Mac** uses a pinned operator signing key, a fixed model manifest and an access list. A local node accepts encrypted messages only on loopback. Other agent devices require enrollment and a private connection. With the combined command the API listens on port 18787. Keep the local bearer credential and both private keys on their respective devices. A signed Mac response cannot qualify a machine for confidential computing.

**AgentRack Confidential** checks signed offers from operators in a local policy. Before sending an encrypted request, the gateway verifies fresh AMD SEV-SNP evidence bound to the intended node, session key and model. If one operator fails the check the gateway can try a different approved operator before sending. It never automatically resends a prompt. Operators can see connection metadata. AMD receives verifier IP and chip information for certificate checks. Read [AMD's security guidance](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3059.html) and inspect the verifier supplied with the gateway.

No production guest image or public CPU node has been approved. GPU execution is outside this hardware profile. These modes require no Tinfoil account. The operator supplies the hardware and covers its operating costs.

## Costs and marketplace access

Local execution uses your hardware. Verified remote via Tinfoil uses your Tinfoil balance. AgentRack does not collect USDG for inference. RACK access and USDG escrow apply to [marketplace bookings](PAYMENTS.md). Marketplace listings do not certify confidential hardware.
