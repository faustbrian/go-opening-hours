# Security policy

## Supported versions

Only the latest patch of the latest major receives security fixes. V6 is the
current major; v1 to v5 remain published but receive no further releases.

## Reporting

Report vulnerabilities through GitHub private vulnerability reporting. Do not
open a public issue containing exploit details, customer schedules, credentials,
or database contents.

Include the affected version, safe reproduction, impact, and suggested
mitigation. Maintainers assess severity, coordinate a fix and publish a GitHub
security advisory for confirmed vulnerabilities.

The package has no network transport, exporter, background worker, global
registry, unsafe code, or cgo. See the detailed [security model](docs/security.md).
