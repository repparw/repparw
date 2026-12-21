# Ulises Britos

**Linux infrastructure · Backend development · Automation**

I run three NixOS hosts, maintain a Terraform provider for TP-Link routers, and contribute Rust and Go code to open-source projects. I'm based in Argentina and open to remote work in backend development, infrastructure, automation, and technical support.

[Résumé](https://cv.repparw.com/) · [LinkedIn](https://www.linkedin.com/in/ubritos/) · [Linux and API troubleshooting examples](projects/technical-evidence.md)

## Merged contributions

- [Moonshine · Rust](https://github.com/hgaiser/moonshine/pull/250) — Fixed a loop that used a full CPU core when the UDP send buffer filled. The sender now waits for space before it retries.
- [Wealthfolio · Rust](https://github.com/wealthfolio/wealthfolio/pull/2916) — Added Yahoo Finance bond prices. Converted current and historical quotes to unit prices and tested that stock prices stayed unchanged.
- [cliamp · Go](https://github.com/bjarneo/cliamp/pull/592) — Fixed a restart failure when another process reused an old process ID. Added tests for simultaneous starts.
- [Nixpkgs · Nix](https://github.com/NixOS/nixpkgs/pull/603291) — Fixed CUDA detection in Open MPI and added a check that the build enables CUDA when requested.

[More merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Arepparw+-user%3Arepparw&type=pullrequests)

## Selected work

### [NixOS infrastructure](https://github.com/repparw/nix)

Declarative configuration for three hosts: a workstation, a Raspberry Pi 5, and an aarch64 VPS.

- Built with NixOS flakes, Home Manager, reusable modules, and deploy-rs.
- Runs systemd services and containers behind HTTPS, with Authelia SSO and SOPS-managed secrets.
- Monitored with Grafana Cloud, backed up with Restic, checked by CI, and covered by written recovery procedures.

[Architecture and runbooks](https://github.com/repparw/nix/tree/main/docs) · [Case study](projects/nixos-fleet.md)

### [Terraform / OpenTofu provider for TP-Link](https://github.com/repparw/terraform-provider-tplink)

A Python (Pyvider) provider that manages DHCP reservations and port-forwarding rules on an Archer AX23 v2.0. Tested on real hardware.

- Supports import, drift detection, resource replacement, and checks after writes.
- Optional RSA authentication-key pinning, plus a read-only inventory tool.
- Unit tests and Terraform lifecycle tests, with standalone builds for Linux, macOS, and Windows.

[Release v0.2.0](https://github.com/repparw/terraform-provider-tplink/releases/tag/v0.2.0) · [Terraform Registry](https://registry.terraform.io/providers/repparw/tplink/latest) · [OpenTofu Registry](https://search.opentofu.org/provider/repparw/tplink/latest)

[Implementation and tests](https://github.com/repparw/terraform-provider-tplink/tree/main/python) · [Case study](projects/tplink-provider.md)

### [Grafana Cloud monitoring](https://github.com/repparw/grafana)

Version-controlled dashboards and runbooks for fleet monitoring, alerts, and configuration backups. Dashboard changes go through Git Sync and pull requests. I haven't tested a full restore yet.

[Dashboards and runbooks](https://github.com/repparw/grafana)

## Tools

- **Development** · Rust, Go, Python, Bash, Nix
- **Systems** · Linux, NixOS, systemd, containers, DNS, HTTP/TLS, SSH
- **Automation and operations** · Terraform, OpenTofu, GitHub Actions, Grafana, Prometheus, Restic, SOPS
