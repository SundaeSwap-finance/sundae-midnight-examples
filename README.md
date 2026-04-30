# SundaeSwap Midnight Examples

Example [Compact](https://docs.midnight.network/) smart contracts used by the [SundaeSwap Capacity Exchange Service](https://sundae.fi) demo.

## Contracts

### Counter

A minimal counter contract. Maintains a single public `Counter` on the ledger with one circuit (`increment`) that increments it by 1. Used to demonstrate sponsored transactions via the Capacity Exchange Service.

- **Source:** [`contracts/counter/counter.compact`](contracts/counter/counter.compact)
- **Circuits:** `increment`

### Token Mint (Shielded Vault)

A shielded token vault for testing deposit/withdraw balancing patterns. Users can mint test tokens (permissionless — tokens are economically worthless by design), deposit them into the vault, query balances, and withdraw.

- **Source:** [`contracts/token-mint/vault.compact`](contracts/token-mint/vault.compact)
- **Circuits:** `first_deposit`, `deposit`, `withdraw`, `mint_test_tokens`, `own_balance`, `total_held`, `get_token_color`, `admin_prune`, `admin_set_max_depositors`

#### Admin Controls

The token-mint contract includes admin capabilities set at construction:

- **`admin_prune(key)`** — Remove any entry from the balances map
- **`admin_set_max_depositors(new_cap)`** — Adjust the depositor cap (set to 0 to disable new deposits)

### Registry

An on-chain directory of Capacity Exchange Service (CES) servers. Operators register a public network endpoint (IP + port) and an expiry, locking a fixed amount of NIGHT as collateral. Clients query the registry to discover currently-registered, non-expired CES endpoints. Expired entries are claimable by anyone, returning the collateral to a caller-specified address.

- **Source:** [`contracts/registry/registry.compact`](contracts/registry/registry.compact)
- **Circuits:** `registerServer`, `deregisterServer`, `renewRegistration`

## Building

Requires the [Compact compiler](https://docs.midnight.network/) (`compactc` v0.30.0+).

```bash
compactc contracts/counter/counter.compact contracts/counter/out
compactc contracts/token-mint/vault.compact contracts/token-mint/out
compactc contracts/registry/registry.compact contracts/registry/out
```

## License

MIT
