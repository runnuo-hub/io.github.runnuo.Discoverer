# Discovery scout

Search public sources once and read one candidate article with read_url.

This repository contains the Nuo Hub recipe for the **agent** package
`discoverer`. Its public distribution ID is `io.github.runnuo.Discoverer`.

- [Package manifest](package.toml) records the version, target, content digest and file hashes.
- [Listing](metainfo.toml) describes the package and its publisher.
- [Accepted submission](https://github.com/runnuo-hub/hub/pull/2) documents the source, permissions and verification.

The [registry](https://github.com/runnuo-hub/registry) pins a specific
recipe commit for each release. A recipe commit does not publish a package.
When the signed catalog includes this package, open **Marketplace** in
Nuo Desktop or use `nuo package install discoverer` to review the installation.
