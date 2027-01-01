<p align="center">
  <img src=".github/assets/icon.svg" alt="Unbound for Home Assistant" width="128">
</p>

<h1 align="center">Unbound for Home Assistant</h1>

<p align="center">
  Your own DNS resolver as a Home Assistant app (add-on).<br>
  Pi-hole asks Unbound on the same host instead of Google, Cloudflare or your ISP.
</p>

<p align="center">
  <a href="https://github.com/TimInTech/ha-addon-unbound/actions/workflows/ci.yml"><img src="https://github.com/TimInTech/ha-addon-unbound/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="unbound/CHANGELOG.md"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FTimInTech%2Fha-addon-unbound%2Fmain%2Funbound%2Fconfig.yaml&query=%24.version&label=version&color=0F5F7D" alt="Version"></a>
  <img src="https://img.shields.io/badge/arch-amd64%20%7C%20aarch64-138A9E" alt="Architectures: amd64, aarch64">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/TimInTech/ha-addon-unbound?color=1FB37A" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FTimInTech%2Fha-addon-unbound"><img src="https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg" alt="Add this repository to your Home Assistant instance"></a>
</p>

## Why Unbound?

Pi-hole filters DNS, but it still forwards every allowed query to an upstream resolver such as your ISP, Google or
Cloudflare — which then sees your complete query history. With this app, Pi-hole forwards to Unbound on the same
host instead, and Unbound resolves each name itself, starting at the root servers.

- **No single upstream provider** receives all of your queries.
- **DNSSEC validation** rejects forged or manipulated answers.
- **Everything stays on your Home Assistant host** — no extra device, container host or VM.

> Queries to the root, TLD and authoritative servers are unencrypted. Unbound removes the central upstream provider,
> but it does not hide DNS traffic from someone who can observe your internet connection.

## Installation

**You need**

- Home Assistant OS, or another installation with the app store. Home Assistant Container has no apps.
- An `amd64` or `aarch64` system, e.g. Home Assistant Green/Yellow, Raspberry Pi 4/5, x86 mini PC or VM.
- Pi-hole as an app on the same host, using the host network, for example
  [casperklein's Pi-hole app](https://github.com/casperklein/homeassistant-addons/tree/master/pi-hole).
- Outgoing DNS over IPv4 (port 53, UDP and TCP) that your router or provider does not block or redirect.

**Steps**

1. Click the button above, or open *Settings → Apps → App store → ⋮ → Repositories* and add
   `https://github.com/TimInTech/ha-addon-unbound`.
2. Install **Unbound** and start it. There is nothing to configure.
3. In Pi-hole open *Settings → DNS*, disable all upstream servers and set the custom upstream `127.0.0.1#5335`.
   Leave *Use DNSSEC* in Pi-hole disabled — Unbound already validates.

Do not use the DNSCrypt option of that Pi-hole app at the same time: its dnscrypt-proxy also listens on
`127.0.0.1:5335`.

## Check that it works

Run this on a computer in your network and replace `192.0.2.10` with the IP address of your Home Assistant host:

```bash
dig @192.0.2.10 example.com         # expected: status NOERROR with an answer
dig @192.0.2.10 dnssec-failed.org   # expected: status SERVFAIL
```

| Result | Meaning |
| --- | --- |
| `NOERROR`, then `SERVFAIL` | Everything works: names resolve and forged answers are rejected |
| `NOERROR` twice | Pi-hole still uses another upstream server |
| `SERVFAIL` twice | Unbound cannot reach the DNS servers on the internet; check the app's *Log* tab |
| `connection refused` | Pi-hole is not running or does not use the host network |

## How it works

```mermaid
flowchart LR
    clients["LAN clients"] -- "DNS, port 53" --> pihole["Pi-hole app<br/>filtering"]
    pihole -- "127.0.0.1:5335" --> unbound["Unbound app<br/>recursion + DNSSEC"]
    unbound -- "iterative queries" --> internet["Root, TLD and<br/>authoritative servers"]
```

## Features

- **Recursive and caching**, with prefetching of popular entries
- **DNSSEC validation** with an automatically maintained trust anchor (RFC 5011); ships both root keys, KSK-2017
  and KSK-2024
- **Local only:** listens on `127.0.0.1:5335`, not reachable from your network and no conflict with port 53 or mDNS
- **Unprivileged:** runs as the user `unbound` from the first command on, without any Linux capabilities
- **DNS rebinding protection** for private IPv4 and IPv6 ranges

## Good to know

- **Pi-hole depends on it.** Before you stop or remove Unbound, set another upstream server in Pi-hole. Otherwise
  your network loses DNS.
- **Public names with private addresses do not resolve**, for example `*.plex.direct`. Add such a name as a local DNS
  record in Pi-hole.
- **Unbound contacts DNS servers over IPv4 only.** IPv6 addresses (AAAA records) are still returned.
- **"Healthy" only means that the port is open**, not that names resolve. Use the check above.
- **There are no options, by design.** The [documentation](unbound/DOCS.md) explains why.

## Updates

Home Assistant offers a new version after it is published; turn on *Auto update* in the app to install it without
asking. The image is built on your device. All changes are listed in the [changelog](unbound/CHANGELOG.md).

## Quality and maintenance

| Area | What runs |
| --- | --- |
| **CI** (`ci.yml`) | App linter, ShellCheck, `amd64`/`aarch64` builds and `tests/smoke.sh --hardened` (resolution, DNSSEC, restart, unprivileged start with `--cap-drop ALL`) on every push to `main` and every pull request |
| **Package updates** (`package-updates.yml`) | Every Monday: rebuilds the image and compares the Alpine packages with [`unbound/apk-packages.txt`](unbound/apk-packages.txt). On a change, a read-only `check` job runs the smoke test, an `aarch64` build and the linter; only then does the `release` job, which runs no third-party actions, commit a patch release with changelog and create the matching GitHub release |
| **Dependabot** | Weekly pull requests for the Alpine base image and the GitHub Actions, which are pinned to commit SHAs |

GitHub pauses scheduled workflows after 60 days without repository activity; re-enable *Package updates* in the
Actions tab if that happens.

## Help, security and contributing

- **Problem or idea:** [open an issue](https://github.com/TimInTech/ha-addon-unbound/issues/new/choose).
- **Vulnerability:** please report it privately, see [SECURITY.md](SECURITY.md).
- **Pull requests:** see [CONTRIBUTING.md](CONTRIBUTING.md).

## Support

If you like the app and would like to support my work, you can buy me a coffee:

<a href="https://buymeacoffee.com/timintech"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy me a coffee" width="217"></a>

## Credits

[Unbound](https://github.com/NLnetLabs/unbound) is developed by [NLnet Labs](https://www.nlnetlabs.nl/) and
licensed under the BSD 3-Clause license. This project packages it for Home Assistant and is not affiliated with
NLnet Labs or the Home Assistant project.

## License

The files in this repository are licensed under the [MIT License](LICENSE).
