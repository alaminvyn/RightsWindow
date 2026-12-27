# RightsWindow

RightsWindow is a GenLayer Intelligent Contract for issuing usage permissions for one canonical digital asset. When two grants cover the same use and intersect in time, either grant being exclusive is sufficient to block the new grant.

## Contract

Deploy with a 64-character lowercase hexadecimal asset fingerprint. The deployer is the sole issuer. The contract stores up to eight immutable grants for its entire lifetime and provides two public methods.

| Method | Purpose |
| --- | --- |
| `grant(grantee, category, scope, start, end, exclusive, nonce)` | Admit a grant or return a structured outcome |
| `get_grants()` | Read the asset ID, issuer, next nonce, and complete grant history |

Start and end are integer UTC epoch seconds. Each interval includes its start and excludes its end. Grants expire at their end time when evaluated by a consumer. The contract retains expired records, accepts valid historical intervals, and has no revocation method.

The fixed vocabulary is `PAID_SOCIAL_ADS` for paid social advertising, `UNPAID_SOCIAL_POSTS` for organic or explicitly unpaid social posts, and `EDITORIAL_PUBLISHING` for editorial publication. A grant covers one category. Scope is a short English phrase describing one activity. The contract screens it through a restrictive grammar before calling a model. Free-form clauses, geographic restrictions, multiple uses, and exceptions fall outside this interface.

The leader and participating validators separately classify each eligible phrase. A custom equivalence principle compares their canonical labels. Admission requires the agreed label to match the issuer-selected category. The contract independently checks authorization, nonce, interval, duplicates, capacity, and temporal conflict before appending a record. Scope text and model output cannot set any of those fields.

The issuer assigns the asset fingerprint. Consumers must use the registry deployment they recognize for that asset. Exclusivity applies only within that deployment. The registry provides no proof of legal ownership or licensing validity.

## Local verification

Use an existing Python 3.12 environment with the versions in [requirements.txt](requirements.txt) when available. For a fresh setup, create an isolated virtual environment and install those pins. The contract pins its v0.4 runner by hash, and the test and lint commands pin the GenVM manager bundle.

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Run from the project root. Set `RIGHTSWINDOW_TOOLS` to the virtual environment path if reusing an existing one.

```sh
RIGHTSWINDOW_TOOLS="${RIGHTSWINDOW_TOOLS:-$PWD/.venv}"
RIGHTSWINDOW_ARTIFACTS="$(mktemp -d)"
export GENVM_VERSION=v0.6.0-rc14 PYTHONDONTWRITEBYTECODE=1
"$RIGHTSWINDOW_TOOLS/bin/genvm-lint" check contracts/rights_window.py --json
"$RIGHTSWINDOW_TOOLS/bin/python" -B -m pytest -p no:cacheprovider \
  --artifacts-dir="$RIGHTSWINDOW_ARTIFACTS" -q tests/direct
```

## Live verification

All four Studionet transactions finalized. The exclusive grant was accepted, the semantically overlapping grant returned `CONFLICT` with identical finalized state, and the adjacent grant was accepted. The deployed source matches the reviewed file.

[Studionet contract](https://explorer-studio.genlayer.com/address/0x88c7EaFD092d63B78d44A23E7A506eB7571b3715) · [Verification evidence](VERIFICATION_EVIDENCE.md) · [Reviewer guide](REVIEWER_GUIDE.md)
