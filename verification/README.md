# Verification contracts

Run the commands in the [project entry](../README.md) in order. The
manifest keeps each step addressable by name. Stop on any nonzero exit.

- **vector-pins** checks the five ordered file snapshots through the
  Language digest grant. Keep the original vectors unchanged unless
  the independent study and published sources justify a revision.
- **guard-tests** exercises chunk boundaries, case-section recognition
  and rejection of missing observations.
- **suite-canary** reads the six reports in canonical filename order
  through a directory grant. It carries both match windows across reads
  and reports only the failure category. The six producing suites must
  themselves pass before this check.
- **Backend experiments** check the same exact returned values for
  each applicable backend. The Cranelift HKDF input omits only
  `hkdf-a1-block1` as specified in the full corpus. Ed25519 runs on
  research bytecode only. The two backend limitations are recorded in
  [the pressure ledger](../docs/LANGUAGE_PRESSURES.md).
- **without-grant** starts only the explicitly granted Language CLI.
  It expects the two malformed shapes to return code 2 and the other
  five requests to be unsupported with no values. An infrastructure
  error alone never counts as a refusal. It accepts the CLI's sorted
  case IDs and two-space JSON layout, with the cases trailer confined
  to the last two capture pages. The process deadline is 300 seconds.

Native application descriptors bind the source interface and sibling
stdlib. Revalidate the bindings after changes to the source or toolchain.
