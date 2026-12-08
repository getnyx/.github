<div align="center">
  <img src="assets/nyx-readme-header.png" alt="Nyx" width="560" />

  <p><strong>A static security scanner that follows untrusted input across your code, with a browser UI that runs on your own machine.</strong></p>

  <p>
    <a href="https://getnyx.io">Website</a> ·
    <a href="https://getnyx.io/docs/nyx">Docs</a> ·
    <a href="https://github.com/getnyx/nyx/releases">Releases</a> ·
    <a href="https://benchmark.getnyx.io">Benchmarks</a> ·
    <a href="https://demo.getnyx.io">Live demo</a>
  </p>
</div>

Nyx reads a repository, works out where untrusted data enters, and follows it across files to the call where it does harm: a SQL query, a shell command, a file path, an outbound request. Each finding shows that path, so you can check it instead of taking it on trust. Nothing leaves your machine and there is no account.

<p align="center">
  <img src="assets/nyx-demo.gif" alt="A reviewer follows a request path to readFile, inspects the source and marks the finding as investigating in Nyx" width="820" />
</p>

## Get started

Prebuilt binaries for Linux, macOS and Windows are on the [releases page](https://github.com/getnyx/nyx/releases). With cargo-binstall:

```sh
cargo binstall nyx-scanner
```

Scan from the terminal, or open the browser UI and review findings there:

```sh
nyx scan . --no-verify
nyx serve .          # http://127.0.0.1:9700
```

In CI, write SARIF for code scanning and fail the build on high-severity findings:

```sh
nyx scan . --no-verify --format sarif --fail-on HIGH > nyx.sarif
```

Python, JavaScript, TypeScript, Go, Java, PHP, Ruby and Rust are supported. C and C++ are in preview.

<p align="center">
  <img src="assets/nyx-overview.png" alt="Nyx overview page with findings by severity and recent scans" width="405" />
  <img src="assets/nyx-finding-detail.png" alt="A Nyx finding with the source, the sink and the data flow between them" width="405" />
</p>

## Repositories

| Repository | What it is |
|---|---|
| [nyx](https://github.com/getnyx/nyx) | The scanner and its browser UI. Rust, GPL-3.0-or-later. |
| [nyctos](https://github.com/getnyx/nyctos) | Early. Runs Nyx over a repository, then tests a development copy of the app and keeps only the findings it can back with a request and response. AGPL-3.0-or-later. |
| [benchmarks](https://github.com/getnyx/benchmarks) | The benchmark harness behind [benchmark.getnyx.io](https://benchmark.getnyx.io): Nyx and other open-source scanners on the same pinned test suites, scored against each suite's answer key. |
| [website](https://github.com/getnyx/website) | [getnyx.io](https://getnyx.io), [benchmark.getnyx.io](https://benchmark.getnyx.io) and [demo.getnyx.io](https://demo.getnyx.io). |

## Benchmarks

Every published number links to the run that produced it, with the raw findings and the commands to reproduce it. Some of the suites were written by Nyx's authors; results mark those and keep them apart from the independent ones.

## Contact

Report a vulnerability privately through the security advisories of the repository it affects, for example [getnyx/nyx](https://github.com/getnyx/nyx/security/advisories/new). Questions about support or licensing go to [contact@getnyx.io](mailto:contact@getnyx.io).
