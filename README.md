<div align="center">

<a href="https://123infra.io"><img src=".github/assets/hero.gif" alt="123infra.io - Ship production infrastructure. Not another getting-started guide." width="820"></a>

The apps you actually run: Immich, Jellyfin, Vaultwarden, Paperless, Vikunja,
Baikal, Forgejo, the `*arr` stack. All wired into the platform you'd build at work:
Directory SSO, Vault-managed secrets, internal PKI-signed TLS via certmonger,
Prometheus + Grafana + Loki, encrypted Borgmatic backups. One Ansible playbook
on RHEL 10, Rocky, or Alma.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-red?style=flat-square)](LICENSE)
[![NIS2](https://img.shields.io/badge/NIS2-Article_21_mapped-0e7c66?style=flat-square)](https://123infra.io)
[![EU-sovereign](https://img.shields.io/badge/EU-sovereign-003399?style=flat-square)](https://123infra.io)
[![Status](https://img.shields.io/badge/status-pre--release-orange?style=flat-square)](https://123infra.io)

[**Website**](https://123infra.io) · [**Early access**](https://123infra.io) · [**Security**](SECURITY.md)

</div>

> **Status: pre-GA.** This repository is the public home for the source, which
> lands here with the `v1` tag. Until then it carries the licence, the security
> policy, and this overview. Follow along or join the early-access list at
> [123infra.io](https://123infra.io).

---

## What you get

Five things most self-hosted stacks never finish:

- **One login for everything** - FreeIPA is the source of truth for users,
  groups, DNS, Kerberos and the root CA. Keycloak brokers OIDC to every app;
  SPNEGO gives enrolled workstations zero-prompt sign-on. No separate user
  database hiding in some app's config file.
- **Zero plaintext secrets** - HashiCorp Vault (or OpenBao) is the only secrets
  store. One AppRole per service, Vault Agent renders short-lived credentials to
  a file, secret-IDs are deleted after first use. No `.env` files, no secrets in
  git.
- **TLS that never expires** - every internal cert is IPA-signed and auto-renewed
  by certmonger. Traefik v3 is the only thing on :443, with ForwardAuth through
  Keycloak on every browser-facing route.
- **Non-root containers, asserted** - every service is a Podman Quadlet under
  systemd: `ReadOnly`, `NoNewPrivileges`, dropped capabilities, per-service
  memory caps, SELinux enforcing. The baseline is checked at deploy time and the
  unit refuses to start if a directive is missing.
- **Dashboards and backups on day one** - Prometheus + Grafana + Loki +
  Alertmanager ship pre-wired; Borgmatic runs encrypted, deduplicated,
  append-only offsite backups.

## By the numbers

| | |
|---|---|
| **66** Ansible roles | **7** VMs across **9** VLANs |
| **30+** services, every one SSO-gated | **3** OS distros (RHEL, Rocky, Alma 10) |
| **2** stacks per FOSS pair (Terraform/OpenTofu, Vault/OpenBao) | **3** isolated container networks |
| **10** NIS2 Art. 21 sub-clauses mapped | **1** year of audit-log retention |
| **0** plaintext secrets | **0** `setenforce 0` |

## The stack

Packer builds the image, Terraform or OpenTofu provisions the VMs, one Ansible
run configures everything - on Proxmox VE 8 or rented bare-metal, RHEL 10 /
Rocky 10 / AlmaLinux 10, SELinux enforcing throughout.

FreeIPA (identity, DNS, CA) · HashiCorp Vault / OpenBao (secrets, PKI) ·
Keycloak (OIDC SSO) · Traefik v3 (ingress) · PostgreSQL · Forgejo ·
Maddy (SMTP/IMAP) · Podman Quadlets · Prometheus + Grafana + Loki + Alloy +
Alertmanager · Borgmatic · oauth2-proxy.

## Quick start (at release)

```bash
# publishes with the v1 tag
curl -fsSL https://get.123infra.io | bash
```

Six install rails ship: a laptop with Vagrant + libvirt (5 nested VMs, free), an
existing Proxmox cluster, or (hourly) EU bare-metal (OVH, Vultr, Hetzner). Pick one
interactively or with `--rail=<name>`. The installer is idempotent. Safe to
re-run!

## EU-sovereign, NIS2-mapped

No US Cloud Act exposure, no hyperscaler dependency at the data plane, full stack
open source. The NIS2 Article 21 mapping ships in-tree as compliance evidence:
risk, incident handling, business continuity, supply chain, access control,
cryptography, MFA. GAIA-X aligned, built in NL.

## Editions

- **Community Edition - AGPL-3.0, free forever** for AGPL-compliant use.
  Self-host, modify, fork, redistribute. The complete 66-role collection, both
  FOSS pairs first-class.
- **Commercial License** for MSPs, SaaS builders, and proprietary deployments
  that cannot meet AGPL source-disclosure. Waives copyleft. Supports
  community edition development and maintenance.
  Contact
  [b2b&#64;123infra.io](mailto:b2b@123infra.io).

See [123infra.io](https://123infra.io) for the full comparison.

## Follow along

- Website and early-access list: [123infra.io](https://123infra.io)
- Full documentation lands with v1: [docs.123infra.io](https://docs.123infra.io)
- Questions: [hello&#64;123infra.io](mailto:hello@123infra.io)
- Watch this repository for the v1 release.

## Security

See [SECURITY.md](SECURITY.md) for responsible disclosure. Contact
security&#64;123infra.io; machine-readable per RFC 9116 at
<https://123infra.io/.well-known/security.txt>.

## License

[AGPL-3.0](LICENSE). A separate Commercial License is available for
organizations that cannot comply with AGPL source-disclosure obligations -
contact [b2b@123infra.io](mailto:b2b@123infra.io).

<div align="center">

<a href="https://123infra.io"><img src=".github/assets/logo.png" alt="123infra.io" width="72"></a>

<sub>Made in 🇳🇱. EU-sovereign.</sub>

</div>
