# SPSS SAV/ZSAV fixture generation

Run `generate-fixtures.sps` in IBM SPSS Statistics. It creates the synthetic
fixtures named in `../spss-sav-zsav-1.0.json` under
`C:\Users\admin\Downloads\`.

The script is self-contained. It creates both SPSS multiple-response sets and
ordinary Variable Sets. `weight-and-string-mr.sav` is the explicit oracle for
a case-weight reference and a string-valued MD counted value; these semantics
must not be inferred from the more general set fixture.

Since IBM SPSS exposes no command for defining ordinary Variable Sets, the script
uses bundled `BEGIN PROGRAM Python3` code to materialize
a tiny synthetic dictionary template and then imports only its `VARSETS` with
`APPLY DICTIONARY`. The temporary template is removed automatically.

The generated data is synthetic and is dedicated to CC0 under
[`LICENSE.md`](LICENSE.md). Do not replace it with an externally sourced survey
file: a fixture must exercise a defined semantic feature, not merely be a valid
SAV file.

The preflight fixture is profile-specific: the conformance runner must generate
it with one more variable than the target profile permits.

The supplement manifest `../spss-sav-zsav-1.0-supplement-1.json` names two more
fixtures that are not committed. The runner generates each with any SAV writer
that keeps the exact binary64 bits, as one numeric variable `value` (format
`F8.2`) and three cases in this order:

- `negative-zero.sav`: bits `0000000000000000` (positive zero),
  `8000000000000000` (negative zero) and `3ff0000000000000` (1).
- `nan.sav`: bits `3ff0000000000000` (1), `7ff8000000000000` (a quiet NaN)
  and `4000000000000000` (2).

The expected outcomes are those of the special numeric value rules in
[`../../docs/conformance-supplement-0.6.md`](../../docs/conformance-supplement-0.6.md).
