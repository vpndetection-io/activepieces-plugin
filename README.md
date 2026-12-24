# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin) VPNDetection Activepieces Piece

[![npm](https://img.shields.io/npm/v/@vpndetection/activepieces-piece)](https://www.npmjs.com/package/@vpndetection/activepieces-piece)
[![license](https://img.shields.io/github/license/vpndetection-io/activepieces-plugin)](LICENSE)

Look up one address or a whole list in an [Activepieces](https://www.activepieces.com) flow and branch on the answer, or give the same lookup to its agents as a tool. The answer comes from [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin): whether the address hides a VPN, a proxy, Tor or a relay, and where it is.

## Getting Started

The piece comes from npm. In Activepieces, open **Platform Admin** > **Pieces**, press **Install Piece**, and enter:

- **Piece Name**: `@vpndetection/activepieces-piece`
- **Piece Version**: the [latest one on npm](https://www.npmjs.com/package/@vpndetection/activepieces-piece)

If the button is locked, your Activepieces plan doesn't allow pieces of your own. Otherwise add VPNDetection to a flow and connect it with a key from [our console](https://app.vpndetection.io/api/keys?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin). A free one will do for this flow, and takes no card.

## Sort giveaway entries as they come in

You give away a pair of headphones, and one person enters forty times over a VPN. A webhook brings each entry with the address your site saw. After it, three steps do the sorting:

1. **Lookup IP**, its **IP Address** picked from the webhook's body. Under **Error handling**, turn on **Add Error Handler**, which gives the step a **Success** and a **Failure** branch.
2. In **Success**, a **Router** with **Execute** on **Only the first (left) matching branch**. Each branch has one condition, picked from the lookup's output, with **Is true (Boolean)**:

    | Branch | Condition | Do |
    | --- | --- | --- |
    | Relay | `is_relay` | allow: count the entry |
    | Tor | `is_tor` | refuse, and tell them why |
    | VPN | `is_vpn` | ask: email a link, count the entry once it's clicked |
    | Otherwise | | allow |

3. In **Failure**, record: save the entry with a note that nobody checked it, and look again before you draw.

Keep the relay on the left. `146.75.128.1`, one of iCloud Private Relay's addresses in Chicago, is in proxy networks as well, so a branch on proxies to the left of it would turn down people whose only offense is an iPhone. Try the flow with `130.41.255.20` (an office behind Prisma Access), `23.129.64.131` (Tor) and `37.120.211.123` (NordVPN in Warsaw).

For a branch on the country, use `location.country`, which every key answers. [The API reference](https://docs.vpndetection.io/api?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin) lists the rest of the output.

## When the answer is partial

Every answer has a field of ours, `partial`. It's `true` when your key's plan leaves out at least one of the flags for hosting, CDNs and the five kinds of proxy. That makes it a fact about your key and not about the visitor: a free key gets `true` for every public address.

So read it once, when you build the flow. If it's `true` and you want a branch on proxies, run the step on any public address and look for `is_resproxy` and the others in its output. If they aren't there, the branch needs [a plan that answers them](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin).

**Never branch on "Is false (Boolean)".** To Activepieces, a field that doesn't exist is false, so "`is_dcproxy` is false" lets everybody by on a key that never looked.

## Check the whole list before you draw

On a paid plan, **Lookup IPs** answers for as many as 1,000 addresses at once. (With a free key the step fails: `VPNDetection answered 402: POST /batch needs a paid plan`.) Give it the list of addresses, and it returns them in the same order, each with the text you sent as `input`. Shortened to a few fields:

```json
{
  "results": [
    { "input": "130.41.255.20", "is_relay": true, "is_tor": false, "is_vpn": false, "partial": true },
    { "input": "23.129.64.131", "is_relay": false, "is_tor": true, "is_vpn": false, "partial": true },
    { "input": "37.120.211.123", "is_relay": false, "is_tor": false, "is_vpn": true, "partial": true }
  ],
  "errors": [
    { "input": "n/a", "status": 400, "error": "not a valid IP address" }
  ]
}
```

Follow it with **Loop on Items** over `results`. The step succeeds even when some addresses got no answer, so do something with `errors` as well. If your quota runs out halfway, that's where the second half is, each address with a `429`. An address that is in the list twice is looked up and returned once, so match your entries by `input`.

## When a step fails

It fails with our API's own words, such as `VPNDetection answered 401: invalid API key`. `The IP address is empty` means that the field is mapped to something the trigger didn't send. A `429` that [says your quota is used](https://docs.vpndetection.io/api/rate-limits?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin) stays until the quota resets, so **Retry on Failure** doesn't help there, though it does when the connection to us dropped.

## Let an agent look things up

Add **Lookup IP** to an agent as a piece tool, leave the address on **Let agent decide**, and ask it which of today's entries came over a VPN. The description it reads says that a missing flag was never checked. An assistant connected to Activepieces' own MCP server can find the piece as well, and put it in a flow for you.

Each lookup sends us the address, your key and the piece's version. [Our privacy policy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin) covers the rest.

## Development

`piece/` only builds inside a checkout of Activepieces. The first script gets one, at the commit in `ACTIVEPIECES_REF`, and the second puts the piece in it, runs its tests and leaves the npm package in `out/`:

```bash
bash scripts/fetch.sh
docker run --rm -v "$PWD:/app" -w /app -e CI=true oven/bun:1.4.4 bash scripts/build.sh
```

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=activepieces-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
