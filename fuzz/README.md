# Fuzzing (ROADMAP C-16)

Property tests use [bolero](https://github.com/camshaft/bolero) and live with the contract's
other tests in `contracts/pact/src/test/fuzz.rs`, where they can reach the test fixture and the
crate-internal hashing used to sign attestations.

| Target | Property |
|---|---|
| `fuzz_amounts_always_sum_to_cap` | Random caps, verdict amounts, settle amounts and paths always end with `paid + returned == cap`, an empty escrow and no lost tokens (invariant 2). |
| `fuzz_verdict_requires_valid_signature` | Random signatures, and valid signatures over a changed attestation, never record a verdict. |
| `fuzz_deadlines_never_trap` | Random deadlines and ledger jumps never trap: every call returns a value or a contract error. |
| `fuzz_metered_amounts_sum_to_cap` | Random caps, unit prices and voucher units: `close_meter` pays `units × unit_price` and returns the rest with an empty escrow, or rejects an over-cap product without moving funds. |
| `fuzz_usage_voucher_binds_pact_key_and_units` | A usage voucher with a random or corrupted signature, another pact's voucher, a different (including decreasing) unit count or a foreign meter key never settles; the untouched voucher still does. |

## Running

```bash
cargo test fuzz                     # bounded: 200 cases per target, part of CI (`ci.yml`)
cargo install cargo-bolero --version 0.13.5 --locked --no-default-features --features libfuzzer
cargo bolero test --package pactwright-pact --profile release --sanitizer NONE \
  --time 120s --corpus-dir target/fuzz-corpus/fuzz_amounts_always_sum_to_cap \
  --crashes-dir target/fuzz-crashes/fuzz_amounts_always_sum_to_cap \
  test::fuzz::fuzz_amounts_always_sum_to_cap
```

`--profile release` is required because the workspace has no `fuzz` profile and its release profile
keeps `codegen-units = 1`; `--sanitizer NONE` avoids the nightly-only `-Zsanitizer=address` flag.

## Weekly run and crash artifacts

`.github/workflows/fuzz-weekly.yml` runs every target above every Monday (and on manual
`workflow_dispatch`) with a 120-second budget per target. The corpus lives under
`target/fuzz-corpus/<target>` and is restored from and saved to the Actions cache between runs.
When a target fails, the run fails and the crashing input is uploaded as the `fuzz-crash`
workflow artifact (from `target/fuzz-crashes/<target>`).

To reproduce a crash locally from that artifact:

```bash
# download the `fuzz-crash` artifact from the failed run and unpack it; it contains
# <target>/<crashing-input> files
mkdir -p /tmp/crash-repro /tmp/crash-out
cp <artifact>/fuzz_metered_amounts_sum_to_cap/<crashing-input> /tmp/crash-repro/
cargo bolero test --package pactwright-pact --profile release --sanitizer NONE \
  --time 5s --corpus-dir /tmp/crash-repro --crashes-dir /tmp/crash-out \
  test::fuzz::fuzz_metered_amounts_sum_to_cap
```

Replace the target name with the directory the artifact file came from. LibFuzzer runs every
input in the corpus on startup, so the crashing input fails immediately and is written again to
`/tmp/crash-out/`.
