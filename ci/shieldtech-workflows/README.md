# ShieldTech workflow definitions

These definitions record the source repository's integration, deployment, and
release workflows. GitHub Actions loads the OWASP workflows from
[.github/workflows](../../.github/workflows). The files here also support the
existing tests for release and deployment configuration.

The OWASP baseline runs source and packaging checks with read-only repository
permissions. Before enabling a historical workflow in OWASP/DUSK, review its
repository references, external destinations, identities, environment approvals,
and triggers. The ShieldTech repository remains the location for existing
releases and open migration-period work.
