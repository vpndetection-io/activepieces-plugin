# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 0.0.7 - 2026-12-24

Update from any earlier version. If your server's way out opens TLS and signs it again with a certificate of your own, name that certificate's authority in `NODE_EXTRA_CA_CERTS` first, since lookups fail without it.

### Fixes

- Check the certificate of our API on every request: Activepieces' shared client doesn't, so somebody on the way could have read your key and answered in our place ([`29d1c7f`](https://github.com/vpndetection-io/activepieces-plugin/commit/29d1c7fa6ee050751fbedfc15e2350b6dbebbe9e))
- Fail the step when what comes back is no JSON, which used to pass for an address with no flag set ([`29d1c7f`](https://github.com/vpndetection-io/activepieces-plugin/commit/29d1c7fa6ee050751fbedfc15e2350b6dbebbe9e))
- Say that the API can't be reached, or what it answered, when a connection can't be saved for another reason than the key ([`29d1c7f`](https://github.com/vpndetection-io/activepieces-plugin/commit/29d1c7fa6ee050751fbedfc15e2350b6dbebbe9e))

## 0.0.6 - 2026-12-24

### Fixes

- Never list a refused entry of Lookup IPs among its answers: `constructor` came back as an address with no flag set ([`0a85692`](https://github.com/vpndetection-io/activepieces-plugin/commit/0a856920220df5155a91acc5e94106960c5b6537))
- Take only an address in Lookup IP: `myip` was answered for Activepieces' own server ([`0a85692`](https://github.com/vpndetection-io/activepieces-plugin/commit/0a856920220df5155a91acc5e94106960c5b6537))

## 0.0.5 - 2026-12-21

### Fixes

- Read the ISP proxy flag in Lookup IP and Lookup IPs ([`0b50319`](https://github.com/vpndetection-io/activepieces-plugin/commit/0b50319c27e5d4204a6c790c4eeedf21355b6989))

## 0.0.4 - 2026-12-16

### Fixes

- Publish to npm as `@vpndetection/activepieces-piece`, which Activepieces' MCP tools can find by name: install the piece under that name from now on ([`86ef6fc`](https://github.com/vpndetection-io/activepieces-plugin/commit/86ef6fc6613a471b8cd19735d33d079bb5f36039))

## 0.0.3 - 2026-12-15

### Fixes

- Send `vpndetection-activepieces/<version>` as the User-Agent ([`5e469a1`](https://github.com/vpndetection-io/activepieces-plugin/commit/5e469a170e1b48afec18e9fb6ff9db0c7ba09ee3))

## 0.0.2 - 2026-12-15

### Fixes

- Fail an empty IP address before any request ([`24f515d`](https://github.com/vpndetection-io/activepieces-plugin/commit/24f515d91e622a74e3e9928386efee1610a7339a))

## 0.0.1 - 2026-12-15

### Features

- VPNDetection's piece for Activepieces: Lookup IP and Lookup IPs ([`7516716`](https://github.com/vpndetection-io/activepieces-plugin/commit/7516716c8a25aaf6767aae8c93ac5b0da272f640))
