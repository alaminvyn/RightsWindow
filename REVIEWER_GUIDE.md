# Reviewer guide

## Verify admission locally

Run the lint and direct-mode checks in the [README](README.md). The tests confirm which grant records are stored and compare state before and after rejected attempts. Direct mode executes the leader path with mocked model answers. The validator test explicitly replays verification with different answers and demonstrates disagreement on a different valid classification.

The contract accepts only one bounded use phrase and supplies it to the model as a JSON field. Its grammar excludes instructions, punctuation, exceptions, and unsupported qualifiers. The substantive validator repeats the classification from the same phrase and compares the resulting label. A malformed leader output cannot pass validation, and a validator model error is disagreement. If models make the same classification error, agreement cannot detect it. The grammar and fixed vocabulary limit the scope of that risk.

An interval conflict requires all three conditions.

- The two canonical use categories match.
- At least one grant is exclusive.
- `max(new_start, old_start) < min(new_end, old_end)`.

The issuer nonce starts at 1. A successful append uses it as the grant ID and advances it. A rejection leaves the nonce and history unchanged. A duplicate has the same grantee, canonical use, start, end, and exclusivity, regardless of scope wording.

On success, `grant_id` identifies the newly appended grant. For `DUPLICATE` or `CONFLICT`, it identifies a stored matching or conflicting grant. Other rejection outcomes return `grant_id` 0. `AMBIGUOUS` includes phrases outside the grammar. `SCOPE_MISMATCH` indicates that the classifier returned a different supported category. `MODEL_ERROR` represents a malformed response in leader execution, and the validator rejects that execution. A failed consensus is a transaction outcome, with no record appended.

## Four-transaction Studionet verification

All four transactions below finalized. See the [verification evidence](VERIFICATION_EVIDENCE.md) for the deployed address, receipts, fee quotes, and finalized snapshots.

Use stable Studionet, chain ID 61999, at `https://studio.genlayer.com/api`. Use one approved issuer account. Confirm FitAlloc has no signing session in progress before accessing the signer. Submit the transactions sequentially. These asset and grantee values are demo identifiers. No transfers to the grantees are required.

- Asset ID `abababababababababababababababababababababababababababababababab`
- Grantee A `0x1111111111111111111111111111111111111111`
- Grantee B `0x2222222222222222222222222222222222222222`
- Category for all writes `PAID_SOCIAL_ADS`

| Transaction | Inputs | Expected finalized result |
| --- | --- | --- |
| 1. Deploy | Constructor receives the asset ID above | Empty history, issuer equals deployer, next nonce 1 |
| 2. Grant | A, category, `paid social ads`, 1800000000, 1800003600, exclusive `true`, nonce 1 | `ACCEPTED`, grant 1, next nonce 2 |
| 3. Grant | B, category, `sponsored Instagram ads`, 1800001800, 1800005400, exclusive `false`, nonce 2 | `CONFLICT`, grant 1. Entire finalized view equals the view after transaction 2 |
| 4. Grant | B, category, `sponsored Instagram ads`, 1800003600, 1800007200, exclusive `true`, nonce 2 | `ACCEPTED`, grant 2. The second start equals the first end and the next nonce is 3 |

For a future approved run, prepare fresh fee estimates before each signature using this quote-only workflow.

1. For deployment, pass the reviewed source bytes and exact constructor input to `encode_tx_data_deploy(source_bytes, False, [asset_id])` from `genlayer_py.consensus.consensus_main`. Ask Studionet `sim_estimateTransactionFees` for a `type: "deploy"` request with the approved issuer as `from`, the zero address as `to`, the encoded payload as `data`, and `transaction_hash_variant` set to `latest-final`. Require a successful simulation and a fresh recommended fee preset before signing.
2. For each grant, quote the exact arguments against finalized prior state using the SDK's `estimate_transaction_fees_for_write` with the issuer, method `grant`, and `TransactionHashVariant.LATEST_FINAL`. Encode each grantee with `CalldataAddress` from `genlayer_py.types`. Quote the conflict transaction as well. It runs the classifier and returns a business outcome.
3. Use each quote's `distribution`, `feeValue`, and `messageAllocations` if present. Keep leader-only mode disabled. Record the quote and confirm the wallet shows its fee before signing.

Wait for `FINALIZED` and inspect `FINISHED_WITH_RETURN` and the decoded return value. Transaction 3 should finish execution successfully and return `CONFLICT`. Use `get_grants` with the SDK's `TransactionHashVariant.LATEST_FINAL` after each step. Preserve the complete snapshots after transactions 2 and 3 for equality comparison. Verify the deployed source matches the reviewed source and retain each transaction hash, Explorer link, consensus result, and fee. If a result differs from the table, stop the sequence and record the observed result. Do not resubmit merely because finalization is delayed.

## Scope of this version

Each deployment covers one asset and one issuer. Eight grant records are available for the deployment's lifetime, including expired grants. The contract has no revocation method. The use vocabulary is fixed, and enforcement applies only inside this registry. A recorded permission provides no proof of legal ownership or licensing validity.
