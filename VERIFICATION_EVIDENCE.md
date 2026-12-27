# Verification evidence

## Local

| Check | Result |
| --- | --- |
| Python and GenVM | Python 3.12.16, cached manager bundle `v0.6.0-rc14`, pinned v0.4 runner |
| Official lint and validation | Passed using `genvm-linter` 0.12.0rc1. Validation loaded `RightsWindow` with one constructor argument, one write method, and one view |
| Focused direct tests | 11 passed with `genlayer-test` 0.30.2 and pytest 9.2.0 |
| Validator replay | Matching independently mocked classifications agree. A different valid label, ambiguity against a supported label, and malformed output disagree |
| State integrity | Tests compare complete histories and nonce after rejection and confirm the eighth grant is retained when the ninth is refused |
| Studionet payload preparation | The planned constructor and three grant payloads round-tripped offline through the pinned Python SDK. All four use full consensus mode |
| Reviewed contract SHA-256 | `5b97949c476ed0b446120be4e9713329ac3915219e1115b970150c15c02c5985` |
| Submission description | 811 characters, including the final newline |

Direct tests use mocked model responses and explicit validator replay. The Studionet section records live consensus separately.

## Studionet

The phrase grammar screens scope input. The leader classifies eligible wording through `exec_prompt`, and the validator independently repeats classification on the phrase through `gl.vm.run_nondet`. The contract compares canonical labels, then checks the selected category and enforces the interval rule. Agreement cannot rule out shared model errors.

Stable Studionet chain 61999. Approved issuer `0xf6dBF59cCaA56D044c3e7Bb72a136B96C277d52B`.

Finalized and verified transactions: **4/4**.

Contract [0x88c7EaFD092d63B78d44A23E7A506eB7571b3715](https://explorer-studio.genlayer.com/address/0x88c7EaFD092d63B78d44A23E7A506eB7571b3715).

The deployed source matches the reviewed file, SHA-256 `5b97949c476ed0b446120be4e9713329ac3915219e1115b970150c15c02c5985`.

| Step | Explorer transaction | Status | Consensus / execution | Business outcome | Protocol deposit (wei) |
| --- | --- | --- | --- | --- | ---: |
| 1. Deploy | [`0x6157b445e018e828fa98b9537a54a611dfb53782b3f856b50db8e5f665510627`](https://explorer-studio.genlayer.com/tx/0x6157b445e018e828fa98b9537a54a611dfb53782b3f856b50db8e5f665510627) | FINALIZED | MAJORITY_AGREE / FINISHED_WITH_RETURN | — | 94679100002588 |
| 2. Exclusive grant | [`0x6cde8c7da8209c1d5f79658436643f801f2aa0965dac6b1a840f270370c78685`](https://explorer-studio.genlayer.com/tx/0x6cde8c7da8209c1d5f79658436643f801f2aa0965dac6b1a840f270370c78685) | FINALIZED | MAJORITY_AGREE / FINISHED_WITH_RETURN | ACCEPTED 1 | 94729500002588 |
| 3. Semantic conflict | [`0x6929706ccda0a794966ef2aee23fb8734f0c66f5ee27398f26181fc0e1135564`](https://explorer-studio.genlayer.com/tx/0x6929706ccda0a794966ef2aee23fb8734f0c66f5ee27398f26181fc0e1135564) | FINALIZED | MAJORITY_AGREE / FINISHED_WITH_RETURN | CONFLICT 1 | 94728000002588 |
| 4. Adjacent grant | [`0x6772b7b091bd63a6499c5f320d1420777acc8a6e6b54eff7dd30e99e54d6f4b6`](https://explorer-studio.genlayer.com/tx/0x6772b7b091bd63a6499c5f320d1420777acc8a6e6b54eff7dd30e99e54d6f4b6) | FINALIZED | MAJORITY_AGREE / FINISHED_WITH_RETURN | ACCEPTED 2 | 94729500002588 |

All four finalized deposits matched their fresh quotes. The receipts record 0.000378866100010352 test GEN in protocol deposits and 0.000314777750000000 test GEN in execution consumption.

### 1. Deploy

Finalized receipt checked at `2026-12-27T17:46:22+00:00`. The quote was recorded at `2026-12-27T17:42:45+00:00`.

Receipt votes: 4 agree, 1 idle.

The receipt reports execution consumption of `78675250000000` wei.

```json
{
  "asset_id": "abababababababababababababababababababababababababababababababab",
  "grants": [],
  "issuer": "0xf6dBF59cCaA56D044c3e7Bb72a136B96C277d52B",
  "next_nonce": 1
}
```

### 2. Exclusive grant

Finalized receipt checked at `2026-12-27T17:48:42+00:00`. The quote was recorded at `2026-12-27T17:46:43+00:00`.

Receipt votes: 3 agree, 2 idle.

The receipt reports execution consumption of `78701250000000` wei.

```json
{
  "asset_id": "abababababababababababababababababababababababababababababababab",
  "grants": [
    {
      "category": "PAID_SOCIAL_ADS",
      "end": 1800003600,
      "exclusive": true,
      "grant_id": 1,
      "grantee": "0x1111111111111111111111111111111111111111",
      "scope": "paid social ads",
      "start": 1800000000
    }
  ],
  "issuer": "0xf6dBF59cCaA56D044c3e7Bb72a136B96C277d52B",
  "next_nonce": 2
}
```

### 3. Semantic conflict

Finalized receipt checked at `2026-12-27T17:50:22+00:00`. The quote was recorded at `2026-12-27T17:48:55+00:00`.

Receipt votes: 3 agree, 2 idle.

The receipt reports execution consumption of `78700000000000` wei.

The entire finalized view exactly matches the view after transaction 2.

```json
{
  "asset_id": "abababababababababababababababababababababababababababababababab",
  "grants": [
    {
      "category": "PAID_SOCIAL_ADS",
      "end": 1800003600,
      "exclusive": true,
      "grant_id": 1,
      "grantee": "0x1111111111111111111111111111111111111111",
      "scope": "paid social ads",
      "start": 1800000000
    }
  ],
  "issuer": "0xf6dBF59cCaA56D044c3e7Bb72a136B96C277d52B",
  "next_nonce": 2
}
```

### 4. Adjacent grant

Finalized receipt checked at `2026-12-27T17:52:35+00:00`. The quote was recorded at `2026-12-27T17:51:18+00:00`.

Receipt votes: 4 agree, 1 idle.

The receipt reports execution consumption of `78701250000000` wei.

```json
{
  "asset_id": "abababababababababababababababababababababababababababababababab",
  "grants": [
    {
      "category": "PAID_SOCIAL_ADS",
      "end": 1800003600,
      "exclusive": true,
      "grant_id": 1,
      "grantee": "0x1111111111111111111111111111111111111111",
      "scope": "paid social ads",
      "start": 1800000000
    },
    {
      "category": "PAID_SOCIAL_ADS",
      "end": 1800007200,
      "exclusive": true,
      "grant_id": 2,
      "grantee": "0x2222222222222222222222222222222222222222",
      "scope": "sponsored instagram ads",
      "start": 1800003600
    }
  ],
  "issuer": "0xf6dBF59cCaA56D044c3e7Bb72a136B96C277d52B",
  "next_nonce": 3
}
```

The live grant cases exercised paid-social wording from the fixed three-category vocabulary on a hosted development network. The receipts record the panel's votes, including idle votes, and do not establish classification accuracy on other inputs. This deployment covers one issuer and one asset, with eight available lifetime records and no revocation. Exclusivity applies within this registry. The run establishes neither legal ownership nor licensing validity.
