<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# Bidirectional Forwarding Detection for single-hop IP paths

Can a late control packet revive an expired session? The design separates packet admission, the monotonic clock and the session generation.

**Planning stage.** This repository describes a proposed library for [Qedran](https://github.com/glebvmx/rattler). It has no executable, checked protocol proofs or release.

[Design](DESIGN.md) · [Roadmap](ROADMAP.md) · [Proof goals](PROOFS.md) · [RFC scope](docs/RFC.md) · [Next task](HANDOFF.md)

## First acceptance case

Use an unauthenticated 24-byte Control packet. Vary Detect Mult between 0 and 1 and the incoming Hop Limit between 254 and 255. Replay a queued timer event tagged locally with the previous session generation. It must not refresh the deadline. A delayed unauthenticated wire packet carries no such local generation tag.

## Qedran

**Designed for AI. Verified by mathematics.**

AnTT checks individual properties against explicit models and assumptions. The language's positioning makes no claim of full compiler correctness or verification of this design.

[Apache-2.0](LICENSE) · [Brand guide](https://github.com/glebvmx/rattler/blob/main/BRAND.md)
