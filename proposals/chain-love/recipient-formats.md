# [DBIP] Filter faucets by the recipient address formats they accept

### Proposal type

Add column

### Affected scope (files/folders/chains)

`references/offers/faucets.csv`, existing faucet listing headers, schema metadata and the [Faucets wiki](https://github.com/Chain-Love/chain-love/wiki/Faucets). Pilot on Ethereum Hoodi/Sepolia and Filecoin Calibration.

### Motivation / problem statement

Can a developer with only a 0x address use a Filecoin Calibration faucet? Can someone paste an ENS name directly into a Sepolia faucet? A filter on the destination chain cannot answer either question. Two offers already document the answers in [additionalNotes at 6379f03](https://github.com/Chain-Love/chain-love/blob/6379f038ba982b6d93ed965c0a9e8d9635021209/references/offers/faucets.csv#L9-L13). Both have the same login and CAPTCHA flags.

This concerns the recipient input to a claim. It is independent of the claim channel (#6439), eligibility checks (#2547) and the asset dispensed (#4621).

### Detailed proposal

Add an optional `recipientFormats` column to faucets. Store a JSON array of distinct strings describing the recipient identifiers accepted directly by the faucet. A match means the user can enter that format without first converting or resolving it themselves.

Initial controlled values based on the existing notes:

- `evm-hex` — 20-byte Ethereum-style 0x address.
- `ens-mainnet` — ENS name resolved on Ethereum mainnet, even if funds arrive on a testnet.
- `filecoin-t0` through `filecoin-t4` — one value per supported Filecoin testnet address protocol.

Examples to verify against provider documentation before backfill:

| Canonical offer | Proposed JSON value | Why |
| --- | --- | --- |
| `chainsafe-faucet` | `["evm-hex","filecoin-t0","filecoin-t1","filecoin-t2","filecoin-t3","filecoin-t4"]` | The notes explicitly list all six inputs. |
| `chain-platform-faucet` | `["ens-mainnet"]` | The notes explicitly name mainnet ENS. Add `evm-hex` once the generic “wallet addresses” wording is verified for each endpoint. |

A blank listing cell inherits the canonical value. A blank effective value means unknown. Treat the array as positive evidence only. Missing values do not prove rejection. A populated listing replaces the entire inherited array, allowing a narrower endpoint to avoid inheriting unsupported options. Keep shared defaults blank where support varies by endpoint. Reject empty arrays, duplicates and unknown codes. Retain evidence links and exceptional restrictions in the existing fields.

**Acceptance check:** a filter for `evm-hex` returns the inherited ChainSafe Calibration listing. A filter for `ens-mainnet` returns the two Chain Platform listings if confirmed on both endpoints. Overriding one with `["evm-hex"]` removes only that endpoint from the ENS results. Existing blank rows remain valid.

AI-assisted proposal based on the repository's current data. No live claims were made.
