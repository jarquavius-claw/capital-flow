# Capital Flow

Live on-chain liquidity monitor: stablecoin balances and chainwide spot-DEX volume across major chains.

## Methodology
- **Stablecoin balance change** is the change in stablecoin balances held on a chain. It can reflect issuance, bridge activity, CEX movements, or chain migration; it is not automatically net-new global capital.
- **DEX volume** is chainwide spot-DEX volume sourced from DefiLlama. It excludes CEX and perpetuals volume.
- The dashboard fetches public DefiLlama endpoints client-side and has no backend, account system, or API keys.
