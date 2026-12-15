# Tapestry

Tapestry coordinates human review of generated visual material. The desktop proof of concept sends an artefact to a simulated display, validates the transfer, and records the review. A host-testable webOS adapter exists, but this repository does not yet ship an installable LG TV app.

## Run the desktop proof of concept

```sh
cargo run -p tapestry-desktop -- "Generate four visual concepts for the Tapestry home screen"
cargo test
```

The desktop flow uses a loopback endpoint called `lounge-loopback`, so you do not need a TV to exercise it. The preview material in this workflow is generated deterministically.

| Component | Responsibility |
| --- | --- |
| [tapestry-core](tapestry-core/) | TAP/1 wire types, identities, sessions, artefacts, reviews and telemetry. |
| [tapestry-desktop](tapestry-desktop/README.md) | Command-line entry point, transport, scoped credentials, review journal, sharing and resource policy. |
| [tapestry-webos](tapestry-webos/README.md) | Receive-side identity and validation boundary for a future native webOS host. It does not render or discover peers. |
