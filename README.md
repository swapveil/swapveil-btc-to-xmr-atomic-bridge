# Bitcoin to Monero (BTC -> XMR) Swap Integration Kit

Developer reference and CLI wrapper for initiating BTC-to-XMR non-custodial swaps with mempool confirmation tracking.

- **Live Swap Terminal:** [https://swapveil.com](https://swapveil.com)
- **Private Send Relay:** [https://swapveil.com/private-send](https://swapveil.com/private-send)
- **SEO Guides & Technical Docs:** [https://swapveil.com/blog](https://swapveil.com/blog)
- **Order Tracker:** [https://swapveil.com/txs](https://swapveil.com/txs)
- **Category:** `core` | **Region:** Global (English)

## Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Source Asset** | Bitcoin (Native SegWit bc1q / Taproot) |
| **Target Asset** | Monero (XMR Standard & Subaddresses) |
| **Confirmations** | 2 BTC block confirmations via Mempool.space |
| **Explorer Audit** | Real-time transaction hash verification |
| **Primary Quote Pair** | `BTC` -> `XMR` |
| **API Base URL** | `https://swapveil.com/api` |

---

## Quick Start (cURL)

### 1. Fetch Live Market Rates
```bash
curl -s "https://swapveil.com/api/rates" | jq .
```

### 2. Create a Non-Custodial Swap Order (`BTC` -> `XMR`)
```bash
curl -s -X POST "https://swapveil.com/api/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "sendCoinId": "btc",
    "getCoinId": "xmr",
    "sendAmount": 0.025,
    "destAddress": "YOUR_XMR_RECEIVING_ADDRESS"
  }'
```

### 3. Sample JSON Response
```json
{
  "order": {
    "id": "SV-7K9M-2P4X",
    "sendCoinId": "btc",
    "getCoinId": "xmr",
    "sendAmount": 0.025,
    "expectedGetAmount": 1.428571,
    "depositAddress": "allocated-watch-only-deposit-address",
    "status": "awaiting_deposit",
    "confirmations": 0,
    "requiredConfirmations": 2,
    "expiresAt": "2026-12-22T20:45:00.000Z"
  }
}
```

### 4. Poll On-Chain Confirmation Status
```bash
curl -s "https://swapveil.com/api/swaps/SV-7K9M-2P4X"
```

---

## Node.js Integration (`index.js`)

```bash
node index.js
```

```javascript
import { getRates, createSwap, getSwapStatus } from "./index.js";

const rates = await getRates();
console.log("Live BTC USD price:", rates.prices["btc"]);

// Replace destAddress with your own XMR wallet before executing
// const order = await createSwap({
//   sendCoinId: "btc",
//   getCoinId: "xmr",
//   sendAmount: 0.025,
//   destAddress: "YOUR_XMR_ADDRESS"
// });
```

## Python Integration (`client.py`)

```bash
python3 client.py
```

```python
from client import SwapVeilClient

client = SwapVeilClient("https://swapveil.com")
rates = client.get_rates()
print("Rates source:", rates.get("source"))
```

---

## Links & Resources

- **Swap Crypto Instantly (No KYC):** [https://swapveil.com/?from=btc&to=xmr](https://swapveil.com/?from=btc&to=xmr)
- **Buy Crypto Desk:** [https://swapveil.com/buy-crypto](https://swapveil.com/buy-crypto)
- **GitHub Organization:** [https://github.com/swapveil](https://github.com/swapveil)

## License

MIT License — see [LICENSE](./LICENSE).
