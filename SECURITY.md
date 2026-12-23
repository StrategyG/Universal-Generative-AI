# Security — Universal-Generative-AI

Reference / dormant repository under the
[StrategyG](https://github.com/StrategyG) umbrella — not a production
service and not production-ready. Do not deploy from this repository
without an explicit owner decision. No license file is present; this
document grants no usage rights.

## Reporting a vulnerability

- Report privately to the repository owner (StrategyG), for example
  through GitHub private vulnerability reporting where that feature is
  enabled for this repository, or another private channel agreed with
  the owner. Do not open a public issue containing exploit details,
  credentials, tokens, or personal data.
- Include the affected component/version, reproduction steps without
  real data, and the observed impact.
- Do not test against other parties' systems/data, and do not run
  disruptive testing without prior written permission.

## Baseline practices

- Never commit secrets: `.env`, API keys, tokens, passwords, private
  keys (`*.pem`/`*.key`), or credential files. Use `.env.example`
  (placeholders only) as the variable-name reference; real values live
  only in the operator's local environment/secret store.
- Suspected credential leakage = rotate immediately and report
  privately.
