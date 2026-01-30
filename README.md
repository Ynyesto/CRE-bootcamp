# CRE Bootcamp

A Chainlink Runtime Environment (CRE) project with secure private key management using macOS Keychain.

The key setup is **generic**: the same Keychain item and shim work for any EVM project (CRE, Hardhat, Foundry). This project uses `CRE_ETH_PRIVATE_KEY=ETH_DEV_PRIVATE_KEY` because the CRE CLI reads `CRE_ETH_PRIVATE_KEY`; a Hardhat or Foundry project would use `PRIVATE_KEY=ETH_DEV_PRIVATE_KEY` in its `.env` and the same shim would resolve it.

## Features

- ✅ **Secure Key Storage**: Private keys stored in macOS Keychain (not in plaintext)
- ✅ **Free Solution**: No paid subscriptions required
- ✅ **Easy to Use**: Automatic key loading when running `cre` commands
- ✅ **TypeScript Workflows**: Ready-to-use TypeScript workflow template

## Quick Start

### 1. Secure Private Key Setup

**Important**: This project uses macOS Keychain to securely store your private key instead of keeping it in plaintext. See [SECURITY.md](SECURITY.md) for complete setup instructions.

Quick setup:
```bash
# Store your private key in Keychain (generic name used across projects)
security add-generic-password -U -s "ETH_DEV_PRIVATE_KEY" -a "antonio" -w "YOUR_PRIVATE_KEY_HERE"

# Preload: so "cre" auto-resolves CRE_ETH_PRIVATE_KEY from Keychain (add to ~/.zshrc)
source "$HOME/.local/bin/keychain-env-shim.sh"
```

### 2. Install Dependencies

```bash
cd prediction-market/my-workflow && bun install
```

### 3. Run Your Workflow

**HTTP-trigger simulation** (create-market flow): from the repo root, run the simulator; when prompted for HTTP trigger input, provide JSON (e.g. a market question). Use `--broadcast` to send a real tx to Sepolia.

```bash
cre workflow simulate prediction-market/my-workflow --broadcast
# When prompted: Enter your input: {"question": "Will Argentina win the 2022 World Cup?"}
```

**Log-trigger simulation** (Day 2 – settlement flow): request settlement on-chain first (see [Log-trigger workflow](#log-trigger-workflow-day-2--settlement)), then:

```bash
cre workflow simulate prediction-market/my-workflow --target staging-settings
```

## Project Structure

```
cre-bootcamp/
├── README.md
├── SECURITY.md
└── prediction-market/
    ├── .env                    # Environment config (CRE_ETH_PRIVATE_KEY=ETH_DEV_PRIVATE_KEY ref)
    ├── project.yaml            # CRE project configuration
    ├── secrets.yaml            # CRE secrets configuration
    └── my-workflow/            # Workflow code
        ├── main.ts             # Entry point; registers HTTP trigger + Log trigger (SettlementRequested)
        ├── httpCallback.ts     # HTTP trigger: create market (parse/validate → report → writeReport)
        ├── logCallback.ts      # Log trigger: on SettlementRequested (decode event, EVM read, AI, settlement)
        ├── gemini.ts           # AI: HTTP to Gemini API, secrets, consensus, caching, response parsing
        ├── workflow.yaml       # Workflow configuration
        ├── config.staging.json # Staging EVM config (market address, chain, gasLimit)
        └── package.json        # Dependencies
```

## Security

This project uses **macOS Keychain** to store your Ethereum private key securely:

- ✅ Private key never stored in plaintext files
- ✅ Protected by macOS Keychain encryption
- ✅ Requires your Mac password to access
- ✅ No third-party services or subscriptions needed
- ✅ Works seamlessly with CRE CLI commands

For detailed security setup and management instructions, see [SECURITY.md](SECURITY.md).

Workflow code and config live in [prediction-market/my-workflow/](prediction-market/my-workflow/); the sections below (CRE integration, triggers, EVM read/write, AI) document how it works.

## Troubleshooting

**"Warning: using default private key"**
- Make sure you've completed the Keychain setup (see SECURITY.md)
- Verify the key is stored: `security find-generic-password -s "ETH_DEV_PRIVATE_KEY" -w`
- If you want plain `cre` to work, add `source "$HOME/.local/bin/keychain-env-shim.sh"` to your `~/.zshrc` (install the scripts from the pk-keychain-management repo); otherwise use `with-keychain -- cre ...`

**"Script not found cre-compile"**
- Run `bun install` in prediction-market/my-workflow
- The `cre-compile` script should be in `package.json` (it's added automatically)

## CRE integration (bootcamp scope)

This project demonstrates a minimal Chainlink Runtime Environment (CRE) flow: an on-chain prediction market that requests settlement, a workflow that listens for the event and produces an AI-derived outcome, and a receiver callback that settles the market and enables payouts.

### Complete flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPLETE FLOW                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  0. DEPLOY CONTRACT (Foundry)                                    │
│     └─► forge create → PredictionMarket deployed on Sepolia      │
│                                                                  │
│  1. CREATE MARKET (HTTP Trigger)                                 │
│     └─► HTTP Request → CRE Workflow → EVM Write → Market Live   │
│                                                                  │
│  2. PLACE PREDICTIONS (Direct Contract Calls)                    │
│     └─► Users call predict() with ETH stakes                     │
│                                                                  │
│  3. REQUEST SETTLEMENT (Direct Contract Call)                   │
│     └─► Anyone calls requestSettlement() → Emits Event         │
│                                                                  │
│  4. SETTLE MARKET (Log Trigger)                                  │
│     └─► Event → CRE Workflow → AI Query → EVM Write → Settled   │
│                                                                  │
│  5. CLAIM WINNINGS (Direct Contract Call)                       │
│     └─► Winners call claim() → Receive ETH payout               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Implemented pieces

- **PredictionMarket on Sepolia** – Deployed contract; users create markets, predict, and request settlement.
- **Event: `SettlementRequested`** – Emitted when settlement is requested; the CRE workflow subscribes to this event to trigger a run.
- **Receiver: `onReport`** – The contract inherits [ReceiverTemplate](prediction-market/contracts/src/interfaces/ReceiverTemplate.sol), which implements `onReport(bytes metadata, bytes report)`. Only the configured Chainlink Forwarder can call it; the workflow delivers the encoded result through the Forwarder.
- **Settlement and payouts** – After `onReport` settles a market, winners can claim via `claim(marketId)`.

### Deploying the contract (Foundry)

From the repo root, run from the `prediction-market/contracts/` directory using the Chainlink Forwarder address for Sepolia as the constructor argument:

```bash
cd prediction-market/contracts
forge create src/PredictionMarket.sol:PredictionMarket \
  --rpc-url "https://ethereum-sepolia-rpc.publicnode.com" \
  --private-key $CRE_ETH_PRIVATE_KEY \
  --broadcast \
  --constructor-args 0x15fc6ae953e024d975e77382eeec56a9101f9f88
```

Example output:

- **Deployer:** `0x31e0FacEa072EE621f22971DF5bAE3a1317E41A4`
- **Deployed to:** `0x9A0703c4a09AE8b8d89C4C9034Bc476a5aa065f0`
- **Transaction:** [Sepolia Etherscan](https://sepolia.etherscan.io/tx/0xa62c7298ea9ea5aff8bf59d8a7334ac7c5d99c507bdf6a78ec1273d86c627588)

### HTTP-trigger workflow (create market)

The workflow exposes an **HTTP trigger** for creating markets. [main.ts](prediction-market/my-workflow/main.ts) registers `cre.capabilities.HTTPCapability` and wires it to [httpCallback.ts](prediction-market/my-workflow/httpCallback.ts). The handler receives a JSON payload (e.g. `{"question": "Will Argentina win the 2022 World Cup?"}`), parses and validates the question, ABI-encodes it, generates a signed CRE report, submits it via `writeReport` to the PredictionMarket contract, and returns the transaction hash.

To simulate locally (with a real on-chain tx):

```bash
cre workflow simulate prediction-market/my-workflow --broadcast
# When prompted: Enter your input: {"question": "Will Argentina win the 2022 World Cup?"}
```

Example result: transaction hash (e.g. `0x3f6863f0...`). Create-market tx on Sepolia: [0x3f6863f0d76d63a5248c8c42c608d00a4669d19affb5bfbe1bac1ef2df03f813](https://sepolia.etherscan.io/tx/0x3f6863f0d76d63a5248c8c42c608d00a4669d19affb5bfbe1bac1ef2df03f813).

**Verify the market was created.** Read market data from the contract with Foundry’s `cast` (market ID `0` is the first created market):

```bash
export MARKET_ADDRESS=0x9A0703c4a09AE8b8d89C4C9034Bc476a5aa065f0
cast call $MARKET_ADDRESS \
  "getMarket(uint256) returns ((address,uint48,uint48,bool,uint16,uint8,uint256,uint256,string))" \
  0 \
  --rpc-url "https://ethereum-sepolia-rpc.publicnode.com"
```

You get the market struct: creator, timestamps, settled flag, confidence, outcome, pool amounts, and the question (e.g. `"Will Argentina win the 2022 World Cup?"`). Use another market ID (1, 2, …) for later markets.

**Where is the HTTP request made?** When you **simulate**, there is no real HTTP call: the CLI asks you for the JSON that *would* be the request body, and your workflow runs as if it had received that body. When the workflow is **deployed** to CRE, CRE exposes an HTTP endpoint; a client (browser, backend, or `curl`) would POST to that URL with the same JSON body to trigger the workflow.

**HTTP trigger authorization.** The workflow is configured with `authorizedKeys` so that only the deployer key can trigger it in production. In [main.ts](prediction-market/my-workflow/main.ts), `AUTHORIZED_CALLER_KEY` is set to the deployer EVM address (`0x31e0FacEa072EE621f22971DF5bAE3a1317E41A4`), and the trigger uses:

```ts
httpCapability.trigger({
  authorizedKeys: [
    { type: "KEY_TYPE_ECDSA_EVM", publicKey: AUTHORIZED_CALLER_KEY },
  ],
});
```

Only requests signed by that key are accepted when the workflow runs in production; the simulator may not enforce this. To allow another caller, add another entry to `authorizedKeys` or replace the key.

**HTTP trigger bootcamp takeaways:** how HTTP triggers work; how to decode JSON payloads (`decodeJson` in [httpCallback.ts](prediction-market/my-workflow/httpCallback.ts)); how to validate input (e.g. required `question`); how to simulate HTTP triggers with `cre workflow simulate prediction-market/my-workflow` and JSON input.

---

### Log-trigger workflow (Day 2 – settlement)

The workflow also registers a **Log trigger** on the `SettlementRequested` event. [main.ts](prediction-market/my-workflow/main.ts) wires `evmClient.logTrigger({ addresses, topics: [SettlementRequested], confidence })` to [logCallback.ts](prediction-market/my-workflow/logCallback.ts). When the contract emits `SettlementRequested(marketId, question)`, the handler: (1) decodes the event, (2) **EVM read** `getMarket(marketId)`, (3) **AI** (Gemini) for outcome and confidence, (4) **EVM write** settlement report via `writeReport` (prefix `0x01` + ABI-encoded marketId, outcome, confidence). Winners can then call `claim(marketId)`.

**Simulating the Log trigger – step 1: request settlement on-chain.** Before simulating, someone must call `requestSettlement(marketId)` on the contract so the event is emitted. From your machine (with `CRE_ETH_PRIVATE_KEY` set, e.g. via Keychain shim):

```bash
export MARKET_ADDRESS=0x9A0703c4a09AE8b8d89C4C9034Bc476a5aa065f0
cast send $MARKET_ADDRESS \
  "requestSettlement(uint256)" \
  0 \
  --rpc-url "https://ethereum-sepolia-rpc.publicnode.com" \
  --private-key $CRE_ETH_PRIVATE_KEY
```

Save the transaction hash. You’ll paste it when the simulator asks for the Log Trigger tx. Example (request settlement tx): [0x570e1a71427f6077283c8844a1e47e624d251e6a3e1bfd22c4fb2ef2819ae87d](https://sepolia.etherscan.io/tx/0x570e1a71427f6077283c8844a1e47e624d251e6a3e1bfd22c4fb2ef2819ae87d).

**Steps 2–5: run the simulation.** From the repo root run `cre workflow simulate prediction-market/my-workflow --broadcast` so the settlement report is sent on-chain. When prompted: (1) choose **Log Trigger** (option 2); (2) enter the **transaction hash** from step 1; (3) enter **event index** `0`. The simulator fetches the receipt and runs [logCallback.ts](prediction-market/my-workflow/logCallback.ts) with that log.

**Expected output (full settlement flow).** Steps 1–2 (event + market read), then Step 3 (Gemini returns e.g. `{"result":"YES","confidence":10000}`), then Step 4 (settlement report written). Example settlement tx on Sepolia: [0xd02b0a0c51f2d443b72689af4d9b68bcab775cdbc81a1e72f2c1941dcef88baa](https://sepolia.etherscan.io/tx/0xd02b0a0c51f2d443b72689af4d9b68bcab775cdbc81a1e72f2c1941dcef88baa).

**EVM Read (log handler).** In [logCallback.ts](prediction-market/my-workflow/logCallback.ts) the handler encodes a call with Viem’s `encodeFunctionData` (e.g. `getMarket(marketId)`), uses `evmClient.callContract(runtime, { call: encodeCallMsg(...), blockNumber })` to read from the chain, then decodes the result with `decodeFunctionResult`. CRE runs reads with **consensus**: multiple DON nodes perform the read, results are compared, BFT consensus is reached, and a single verified result is returned.

**Log trigger + EVM read takeaways:** Log triggers react to on-chain events; event topic = `keccak256(toHex("EventName(types)"))`; decode logs with `decodeEventLog`. For reads: encode the call with Viem, use `callContract`, decode with `decodeFunctionResult`; reads are consensus-verified.

**Step 6: Verify settlement on-chain.** After the workflow has run with `--broadcast`, check that the market is settled:

```bash
cast call $MARKET_ADDRESS \
  "getMarket(uint256) returns ((address,uint48,uint48,bool,uint16,uint8,uint256,uint256,string))" \
  0 \
  --rpc-url "https://ethereum-sepolia-rpc.publicnode.com"
```

You should see `settled: true`, the AI-determined outcome (e.g. `0` = Yes), and the confidence (e.g. `10000`).

**Step 7: Claim winnings.** If you predicted the winning outcome, claim your share of the pool:

```bash
cast send $MARKET_ADDRESS \
  "claim(uint256)" 0 \
  --rpc-url "https://ethereum-sepolia-rpc.publicnode.com" \
  --private-key $CRE_ETH_PRIVATE_KEY
```

Example claim tx on Sepolia: [0xcd1c1071770c23f62a9e9180359df0547a33aeb446dfcada95d47f5c9b262a87](https://sepolia.etherscan.io/tx/0xcd1c1071770c23f62a9e9180359df0547a33aeb446dfcada95d47f5c9b262a87).

---

### Bootcamp complete: what you built

| Capability   | What you built                                      |
|-------------|------------------------------------------------------|
| HTTP Trigger | Market creation via API requests                     |
| Log Trigger  | Event-driven settlement automation                   |
| EVM Read     | Reading market state from the blockchain             |
| HTTP (AI)    | Querying Gemini AI for real-world outcomes           |
| EVM Write    | Verified on-chain writes with DON consensus          |

The workflow now: creates markets on-demand via HTTP; listens for settlement requests via blockchain events; reads market data from the smart contract; queries AI to determine real-world outcomes; writes verified settlements back on-chain; enables winners to claim their rewards.

---

### AI and HTTP (Gemini)

The settlement flow uses an AI step to determine market outcome. [gemini.ts](prediction-market/my-workflow/gemini.ts) exposes `askGemini(runtime, question)`: it calls the Gemini API via CRE’s **HTTP client** and returns a structured response for the workflow to use (e.g. before encoding a settlement report).

**HTTP requests with CRE.** Use `cre.capabilities.HTTPClient()` and `sendRequest(runtime, buildRequest(...), consensusIdenticalAggregation())`. The request builder returns the response (status, body); CRE runs the request across DON nodes and applies **consensus** (e.g. identical aggregation) so the workflow gets a single, agreed result.

**Secrets (API keys).** Never put API keys in code or config. Use `runtime.getSecret({ id: "GEMINI_API_KEY" }).result()` and reference the same `id` in [secrets.yaml](prediction-market/secrets.yaml) (or CRE’s secret store when deployed). The key is injected at runtime and not logged.

**Caching.** To avoid duplicate calls for the same input, set `cacheSettings: { store: true, maxAge: '60s' }` on the request. CRE can reuse a cached response within the TTL.

**Parse and validate AI responses.** Check `ok(resp)`, parse JSON, and validate that required fields exist (e.g. `candidates?.[0]?.content?.parts?.[0]?.text`). Throw on malformed or missing data so the workflow fails fast instead of sending bad data on-chain.

**Gemini: issues and workarounds.**  
- **Prose instead of JSON:** Gemini sometimes returns explanatory text instead of the requested JSON. **Workaround:** Use the API’s **controlled generation**: set `generationConfig.responseMimeType: "application/json"` and `responseSchema` (object with `result`, `confidence`) in the request so the API enforces JSON output. See [gemini.ts](prediction-market/my-workflow/gemini.ts).  
- **Controlled generation + Search:** The API returns `400`: *"controlled generation is not supported with Search tool"*. **Workaround:** Omit the `tools` array (do not use `google_search`) when using `responseMimeType` / `responseSchema`. The model still answers from its knowledge; for well-known events that is sufficient.

**AI/HTTP takeaways:** HTTP via `HTTPClient` and `sendRequest` with an aggregation; secrets via `getSecret` and secrets.yaml; consensus for HTTP (e.g. `consensusIdenticalAggregation`); caching to prevent duplicate calls; always parse and validate AI output. For reliable JSON from Gemini, use `responseMimeType` + `responseSchema` and do not use the Search tool.

---

### Concepts to remember (report, EOA, full flow)

**What is a report?**  
A **report** is the signed package CRE builds from your workflow’s data so the chain can trust it. You give CRE a payload (e.g. the ABI-encoded question); CRE signs it (ECDSA, Keccak256) and wraps it in a standard structure. That report is what gets sent on-chain. The contract (and the Forwarder) can verify it was produced and signed by CRE and wasn’t altered. So: *report = your data + CRE’s signature*, in the format the Forwarder and your `onReport` expect.

**Which EOA starts the transaction?**  
The EOA that signs and pays for the on-chain tx is the one from the **private key you set up for CRE** (e.g. `CRE_ETH_PRIVATE_KEY` in `.env`, loaded via Keychain). When you run `cre workflow simulate prediction-market/my-workflow --broadcast`, the CRE CLI uses that key to sign and send the transaction. So your deployer address (e.g. `0x31e0FacEa072EE621f22971DF5bAE3a1317E41A4`) is the one that “starts” the tx and pays gas.

**Workflow step by step (HTTP → create market):**

1. You run `cre workflow simulate prediction-market/my-workflow --broadcast` and supply JSON (e.g. `{"question": "Will Argentina win the 2022 World Cup?"}`). In simulation there’s no real HTTP request; that JSON is the body that would be sent in production.
2. CRE runs your workflow ([httpCallback.ts](prediction-market/my-workflow/httpCallback.ts)): parse/validate question, read config (chain, market address, gas limit), create EVM client, ABI-encode the question, call `runtime.report(...)` to get a **signed report**, then call `evmClient.writeReport(runtime, { receiver, report, gasConfig })`.
3. CRE (using your key) sends a **real transaction** on Sepolia. That tx is signed by the EOA from `CRE_ETH_PRIVATE_KEY`. The transaction submits the report to the Chainlink Forwarder for your receiver contract.
4. The **Forwarder** receives the report, verifies CRE’s signature, then calls your contract: `PredictionMarket.onReport(metadata, report)`.
5. **PredictionMarket** runs `_processReport(report)`: no `0x01` prefix → decodes report as `(string)` → calls `createMarket(question)` → market is created, `MarketCreated` is emitted.
6. CRE returns the **transaction hash** of the tx from step 3 (the one you see in the simulator and on Sepolia).

### Workflow config: `gasLimit`

In `prediction-market/my-workflow/config.staging.json` (and similar configs), each EVM entry has a `gasLimit`. JSON does not allow comments, so the rationale is documented here: `gasLimit` is set to `"500000"` for this example, which is sufficient for the contract calls used; heavier workflows or different contracts may require a higher value.

## Resources

- [Chainlink CRE Documentation](https://docs.chain.link/cre)
- [CRE Getting Started Guide](https://cre.chain.link/getting-started)
