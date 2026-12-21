# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin) VPNDetection Activepieces Piece

[![npm](https://img.shields.io/npm/v/@vpndetection/activepieces-piece)](https://www.npmjs.com/package/@vpndetection/activepieces-piece)
[![license](https://img.shields.io/github/license/vpndetection-io/activepieces-plugin)](LICENSE)

The official [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin) piece for [Activepieces](https://www.activepieces.com).

It looks up an IP address in a flow, and each action is a tool for Activepieces' agents and MCP servers too.

## Getting Started

In Activepieces, open Settings, then My Pieces, choose Install Piece, and enter `@vpndetection/activepieces-piece` with its [latest version on npm](https://www.npmjs.com/package/@vpndetection/activepieces-piece). Then add the VPNDetection piece to a flow and connect it with an API key from the [console](https://app.vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin). A free key, with no card, answers the basics; a [paid plan](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin), at the volume you need, adds the rest.

## Actions

| Action | Answers |
|---|---|
| Lookup IP | One address: whether it's a VPN, a proxy, Tor or a relay, with its country and network |
| Lookup IPs | Up to 1,000 addresses in one request on a paid plan, each answered as Lookup IP answers it |

Each action returns the API's answer as is, with `partial` set when the key's plan left a field out. A request the API refuses fails the step with the API's own message.

## Development

The piece in `piece/` is its folder in Activepieces' own repository, and builds only there: `scripts/fetch.sh` checks out the Activepieces commit `ACTIVEPIECES_REF` names, and `scripts/build.sh`, run where [bun](https://bun.sh) is, installs, builds, lints and tests the piece there, then bundles it with Activepieces' CLI into `out/`, the npm package:

```bash
bash scripts/fetch.sh
docker run --rm -v "$PWD:/app" -w /app -e CI=true oven/bun:1.4.4 bash scripts/build.sh
```

## Other Integrations

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
