Lienmark is a shared registry on Stellar that helps lenders stop the same car, generator or machine being pledged for two loans. Lenders and borrowers sign each claim together, assets can be held while a loan is processed, and refinancing moves a claim to a new lender in one step. Lienmark holds no funds and is not a legal filing.

# lienmark-contracts

Soroban (Rust) registry that stops the same movable asset being pledged to two lenders.

> Status: design stage. Nothing is deployed or audited.

## The problem
A borrower can offer one car, generator or machine to several lenders who don't share records. Lienmark gives lenders a shared place to check for a claim before paying out, and to record their own.

## Three core features
### 1. Two-key liens
A lien exists only if the lender **and** the borrower both authorise it. A lender cannot tie up an asset on its own.

### 2. Disbursement hold
While a loan is being processed, a lender places a hold of up to 72 hours, approved by the borrower. No one else can claim the asset in that window, which closes the gap between "checked" and "paid". An unused hold lapses by itself.

### 3. Atomic refinance
When a borrower moves a loan, the old lender, new lender and borrower sign one transaction that replaces the lien. The asset is never left unclaimed in between. Repayment happens off-chain.

## Rules
- Only lenders approved by the admin can hold or register.
- One active hold or lien per asset key.
- Every lien has an expiry.
- The admin can flag a dispute but cannot reassign a lien.

## Interface
| Function | Must authorise |
|---|---|
| `init(admin)` | admin |
| `set_lender(lender, approved)` | admin |
| `place_hold(lender, borrower, asset_key, hold_until)` | lender, borrower |
| `cancel_hold(lender, asset_key)` | holding lender |
| `register(lender, borrower, asset_key, doc_hash, expires_at)` | lender, borrower |
| `refinance(from, to, borrower, asset_key, doc_hash, expires_at)` | both lenders, borrower |
| `extend(asset_key, expires_at)` | holding lender, borrower |
| `release(asset_key)` | holding lender |
| `flag_dispute(asset_key)` | admin |
| `get(asset_key)` | none (read) |

`asset_key` and `doc_hash` are `BytesN<32>`. Times are ledger timestamps.

## Privacy and limits
No names, amounts or serial numbers go on-chain. Lender and borrower addresses and timing are public, so borrowers should use a new address per loan. Lienmark holds no funds, is not a legal filing, and only protects among participating lenders.

## Develop
```bash
cargo test
stellar contract build
```

## Good first issues
Hold expiry edge cases, missing-signature tests, refinance by a removed lender, storage TTL extension.

## License
MIT
