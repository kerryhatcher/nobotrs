# Security policy

## Reporting a vulnerability

Please do not open a public issue. Use GitHub's
[private vulnerability reporting](https://github.com/kerryhatcher/nobotrs/security/advisories/new)
for this repository.

You can expect an acknowledgement within 7 days. We aim to share a
remediation plan or assessment within 30 days, and to disclose the fix with
credit to the reporter unless you prefer otherwise.

## Supported versions

| Version | Supported |
|---------|-----------|
| 0.2.x   | Yes       |
| < 0.2   | No        |

## Scope notes

The default build makes no network requests. The opt-in `api-clients`
feature sends analyzed text to GPTZero only when `--gptzero` and an API key
are set. Reports about unintended data egress in the default build are in
scope.
