# PUSHXXXX

**Tagline:** Nuova finanza asimmetrica: crescita controllata, cap ai realizzi, burn sugli exit.

PUSHXXXX è un token ERC-20 su BNB Chain con meccaniche on-chain per la protezione del prezzo e la sostenibilità della crescita:
- **Oracle-driven price up:** ogni BUY incrementa l’oracolo (PUSHUPTOKENUSDTV4) in base agli USDT spesi.
- **Realized-cap 4×:** sui SELL, il ricavo teorico è limitato a 4× rispetto agli USDT cumulativi spesi (per address).
- **Optional burn on SELL:** quota configurabile dei token che rientrano in pool viene bruciata.
- **Whitelist di sicurezza:** trasferimenti abilitati a DODO infra, pool, owner, inventory manager e allowlist.

## Contratti (BSC)
- QuoteVaultV4Full: `0x7Bc462C76651222Dbc04453772C2306AFfc5FE33`
- PegMetaRouterV3Full: `0x9ff7d8790F4eEFc1a506F23881C42BCebded932a`
- Oracle (PUSHUPTOKENUSDTV4): `0xC576E3583B7e6DF32d4AFD4D2db7FfDb31b2042c`
- Token (PUSHXXXXV3): `0xcC4B377BBA35df0d48AeAAcd445518285f6F7A8E`
- PegDPPController V7: `0x51A1787e...0920a7b`
- USDT: `0x55d398326f99059fF775485246999027B3197955`
- MtFeeRateModel: `0x4C9691E25f7cE968f66C2D6a5E7126909F555de7`
- MaintainerCollector: `0xef30e95c39Dde5c1803b36654163e7E325750D09`
- Nuova pool con maintainer: `0xb0b16b7849f7076627e4f2ba087d82b3ea82998a`
- Keeper: `0xB076Ed0249ae5414F39fd2441Fcc6Cee828835DE`
- Chainlink Automation Registry KPUSH: `0xDc21E279934fF6721CaDfDD112DAfb3261f09A2C`

## Operatività chiave
- `setOracle(address)` → imposta l’oracolo.
- `setPeggedPool(address)` → imposta la pool.
- `setInventoryManager(address)` → minter/bruciatore operativo.
- `setAllowed(address,bool)` → consente trasferimenti extra-whitelist (router esterni, relayer, indirizzi amici).
- `setBurnBpsOnSell(uint256)` → BPS di burn lato SELL (0..10000).

## Sicurezza
- Codice basato su OpenZeppelin v5.x.
- Restrizioni di trasferimento perimetrate; owner e inventory manager possono gestire inventario.
- Raccomandato audit indipendente prima di estensioni di permessi.

## Licenza
MIT
