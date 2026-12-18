# Wildroot

Transparent, controllable small-model machine learning for social media and news, alongside an experimental desktop browser ([Wildroot Browser](https://wildroot.io/browser/) · [Linux & Windows downloads](https://wildroot.io/download/)) with decentralized identity, IPFS/Arweave/Sia storage, and one-click publishing of decentralized websites across protocols.

**[Explore the project hub](https://wildroot-io.github.io)** · [Wildroot](https://wildroot.io) · [Model report card](https://wildroot.io/model/) · [Live numbers](https://wildroot.io/numbers/) · Maintained by [keptlive](https://github.com/keptlive)

## Projects

- **[localmail](https://github.com/wildroot-io/localmail)** — Read-only Gmail reader that sorts mail on your own CPU with two fine-tuned 33M ONNX models ([wildroot-mail-v1](https://huggingface.co/bpmatt/wildroot-mail-v1)). No mail leaves the machine.
- **[wildroot-web3-resolution](https://github.com/wildroot-io/wildroot-web3-resolution)** — Resolve names across Handshake, DNS, IPFS, Arweave, ENS, Nostr, AT Protocol, and other networks, with explicit verification boundaries.
- **[hns-nostr](https://github.com/wildroot-io/hns-nostr)** — Resolve Handshake names, NIP-05 addresses, and npubs to Nostr keys, with chain and signature proofs.
- **[hns-odoh](https://github.com/wildroot-io/hns-odoh)** — An Oblivious DNS-over-HTTPS target for Handshake names, with a client and deployment examples.
- **[hns-relay](https://github.com/wildroot-io/hns-relay)** — A Nostr relay with optional NIP-05 write admission for names under a configured domain suffix.
- **[sia-ipfs-bridge](https://github.com/wildroot-io/sia-ipfs-bridge)** — Serve content-addressed data stored on Sia to IPFS through a block index, gateway, delegated routing, and Kubo sidecar.
- **[handshake-apps](https://github.com/wildroot-io/handshake-apps)** — A proposed standard for web apps that sign people in with a Handshake name. Implementation work remains in progress.
- **[searchgate](https://github.com/wildroot-io/searchgate)** — The redemption side of a blind-signature token gate for SearXNG. The issuer is separate; replay tracking is currently in memory.
- **[hns-indexd](https://github.com/wildroot-io/hns-indexd)** — A fork of SiaFoundation/indexd. Wildroot funding-attribution changes live on the hnsone/egress-attribution branch.

## Contributing

Start with a project’s README and its documented limitations. Use that repository’s issues for bug reports and its pull requests for proposed changes. Build and test instructions live alongside the code; CI is available in the Actions tab where configured.

These projects are at different stages of development. A draft standard or a single component should not be treated as a complete deployed platform.
