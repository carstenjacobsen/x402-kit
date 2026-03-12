# x402-kit
Easy [x402 HTTP payment protocol](https://x402.org) implementation for [Stellar](https://stellar.org). Gate your Next.js API routes behind instant micropayments in XLM or USDC — no API keys, no accounts, no subscriptions.

```
npm install x402-stellar
```

## What is x402?

x402 activates the HTTP `402 Payment Required` status code for real machine-to-machine payments. When a client hits a protected endpoint without paying, the server returns a `402` with payment requirements. The client signs a Stellar transaction, retries the request, and gets access — all in one round-trip (~1.5s).

```
Client                          Server
  │                               │
  │  GET /api/premium             │
  │──────────────────────────────>│
  │                               │
  │  402 PAYMENT-REQUIRED: ...    │
  │<──────────────────────────────│
  │                               │
  │  (client signs Stellar tx)    │
  │                               │
  │  GET /api/premium             │
  │  X-PAYMENT: ...               │
  │──────────────────────────────>│
  │                               │
  │  (facilitator settles on-chain)
  │                               │
  │  200 OK                       │
  │  X-PAYMENT-RESPONSE: ...      │
  │<──────────────────────────────│
```

## Quick Start

### Server — Next.js App Router

```ts
// app/api/premium/route.ts
import { withX402 } from 'x402-stellar';

export const GET = withX402(
  async (req) => Response.json({ data: 'premium content' }),
  {
    amount: '0.01',        // 0.01 USDC per request
    asset: 'USDC',
    network: 'testnet',
    payTo: 'G...',         // your Stellar receiving address
    description: 'Access to premium data',
  }
);
```

### Client — AI Agent / Server-to-Server

```ts
import { x402Fetch } from 'x402-stellar';
import { Keypair } from '@stellar/stellar-sdk';

const fetch = x402Fetch({
  keypair: Keypair.fromSecret(process.env.STELLAR_SECRET_KEY!),
  network: 'testnet',
});

const res = await fetch('https://api.example.com/premium');
const data = await res.json();
```

### Client — Browser with Freighter

```ts
import { x402FreighterFetch } from 'x402-stellar';

const fetch = x402FreighterFetch({ network: 'testnet' });

const res = await fetch('/api/premium');
const data = await res.json();
```

## Installation

```bash
npm install x402-stellar @stellar/stellar-sdk @x402/core

# For browser Freighter support (optional):
npm install @stellar/freighter-api
```

## API Reference

### Server

#### `withX402(handler, config)`

Wraps a Next.js App Router route handler with x402 payment gating.

```ts
import { withX402 } from 'x402-stellar';

export const GET = withX402(handler, {
  amount: '0.01',           // human-readable amount
  asset: 'USDC',            // 'XLM' | 'USDC'
  network: 'testnet',       // 'testnet' | 'mainnet'
  payTo: 'G...',            // recipient address
  description?: string,     // shown to user in wallet
  mimeType?: string,        // default: 'application/json'
  maxTimeoutSeconds?: number, // default: 300
  facilitatorUrl?: string,  // default: OpenZeppelin Relayer
});
```

#### `createX402Middleware(routes)`

Next.js `middleware.ts` helper that enforces payments on multiple routes.

```ts
// middleware.ts
import { createX402Middleware } from 'x402-stellar';

export const middleware = createX402Middleware([
  {
    path: '/api/premium',
    amount: '0.01',
    asset: 'USDC',
    network: 'testnet',
    payTo: 'G...',
  },
]);

export const config = {
  matcher: ['/api/premium/:path*'],
};
```

#### `buildPaymentRequired(config, resourceUrl)`

Build a `StellarPaymentRequired` object manually (for custom server frameworks).

```ts
import { buildPaymentRequired, encodeHeader, HEADERS } from 'x402-stellar';

const paymentRequired = buildPaymentRequired(config, 'https://example.com/api');
res.setHeader(HEADERS.PAYMENT_REQUIRED, encodeHeader(paymentRequired));
res.status(402).json({ error: 'Payment required' });
```

### Client

#### `x402Fetch(config)`

Returns a `fetch`-compatible function for server-to-server / AI agent use.

```ts
import { x402Fetch } from 'x402-stellar';
import { Keypair } from '@stellar/stellar-sdk';

const fetch = x402Fetch({
  keypair: Keypair.fromSecret('S...'),
  network: 'testnet',       // 'testnet' | 'mainnet'
  horizonUrl?: string,      // override Horizon URL
});
```

#### `x402FreighterFetch(config)`

Returns a `fetch`-compatible function for browser use with Freighter.

```ts
import { x402FreighterFetch } from 'x402-stellar';

const fetch = x402FreighterFetch({
  network: 'testnet',
  horizonUrl?: string,
});
```

### Facilitator

#### `verifyPayment(facilitatorUrl, payload, requirements)`

Verify a payment payload without settling it on-chain.

```ts
import { verifyPayment, getDefaultFacilitatorUrl } from 'x402-stellar';

const result = await verifyPayment(
  getDefaultFacilitatorUrl('testnet'),
  paymentPayload,
  requirements
);
// { isValid: boolean, invalidReason?: string }
```

#### `settlePayment(facilitatorUrl, payload, requirements)`

Verify and settle a payment on-chain via the facilitator.

```ts
import { settlePayment } from 'x402-stellar';

const result = await settlePayment(facilitatorUrl, payload, requirements);
// { success: boolean, txHash?: string, errorReason?: string }
```

### Utilities

```ts
import { toBaseUnits, fromBaseUnits, encodeHeader, decodeHeader } from 'x402-stellar';

toBaseUnits('0.01', 'USDC')    // '100000' (7 decimals)
toBaseUnits('1', 'XLM')        // '10000000' (stroops)
fromBaseUnits('100000', 'USDC') // '0.0100000'

encodeHeader({ x402Version: 1 }) // base64 JSON string
decodeHeader<T>(base64string)    // parsed object
```

### Constants

```ts
import {
  HORIZON_URLS,           // { testnet, mainnet }
  SOROBAN_RPC_URLS,       // { testnet, mainnet }
  USDC_CONTRACT_IDS,      // { testnet, mainnet }
  OPENZEPPELIN_FACILITATOR_URLS, // { testnet, mainnet }
  CAIP2_NETWORKS,         // { testnet: 'stellar:testnet', mainnet: 'stellar:pubnet' }
  HEADERS,                // { PAYMENT_REQUIRED, X_PAYMENT, X_PAYMENT_RESPONSE }
  X402_VERSION,           // 1
} from 'x402-stellar';
```

## Supported Assets

| Asset | Network | Decimals | On-chain identifier |
|-------|---------|----------|---------------------|
| XLM   | testnet + mainnet | 7 (stroops) | `native` |
| USDC  | testnet | 7 | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |
| USDC  | mainnet | 7 | `CCW67TSZV3SSS2HXMBQ5JFGCKJNXKZM7UQUWUZPUTHXSTZLEO7SJMI75` |

## Facilitator

Payment settlement uses the [OpenZeppelin Relayer](https://channels.openzeppelin.com) by default:

- **Testnet**: `https://channels.openzeppelin.com/x402/testnet`
- **Mainnet**: `https://channels.openzeppelin.com/x402`

The facilitator verifies the signed transaction and submits it to Stellar, acting as a fee sponsor so clients don't need XLM for network fees.

Pass a custom `facilitatorUrl` in the config to use a self-hosted facilitator.

## Architecture Notes

- **Extends `@x402/core`** types for ecosystem compatibility
- **Settlement**: Facilitator-only (OpenZeppelin Relayer)
- **Server frameworks**: Next.js App Router (route handlers + middleware)
- **Client wallets**: Stellar Keypair (agents) and Freighter (browser)
- **Token standard**: XLM native + USDC via Soroban SEP-41 `transfer()`

## License

MIT
