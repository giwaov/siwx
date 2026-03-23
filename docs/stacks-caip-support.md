# Stacks CAIP Support in SIWX

## CAIP-2 Chain ID
Stacks mainnet: `stacks:1`
Stacks testnet: `stacks:2147483648`

## CAIP-10 Account ID
Format: `stacks:1:SP33C21DH86NQ56RYYY69CGD1146H4E5NHNM32W5P`

## CAIP-122 Sign-In
SIWX implements CAIP-122 for standardized sign-in across blockchains.

### Stacks-Specific Notes
- Stacks addresses use the SP (mainnet) or ST (testnet) prefix
- Message signing uses the secp256k1 curve
- Compatible with Leather and Xverse wallets
