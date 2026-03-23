# Sign-In with Stacks Example

## Overview
SIWX (Sign-In with X) supports Stacks blockchain authentication following CAIP standards.

## Setup
```bash
npm install @learnweb3dao/siwx
```

## Stacks Authentication
```javascript
import { SIWXMessage } from '@learnweb3dao/siwx';

const message = new SIWXMessage({
  domain: 'example.com',
  address: 'SP33C21DH86NQ56RYYY69CGD1146H4E5NHNM32W5P',
  chainId: 'stacks:1',
  uri: 'https://example.com',
  version: '1',
  nonce: generateNonce(),
  issuedAt: new Date().toISOString(),
});

const messageStr = message.prepareMessage();
// Sign with Stacks wallet
const signature = await signMessage(messageStr);
```

## Verification
```javascript
const verified = await message.verify({
  signature,
  domain: 'example.com',
});
```
