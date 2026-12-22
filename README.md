# Raven

Junior DevOps engineer. I build infrastructure on Proxmox, automate it with Terraform and Ansible,
and run my own apps in Docker with CI/CD.

### Right now

- **Mimikin 8.0** came out in December: RPG Maker XP, VX and VX Ace games now run in the browser too
- **City of Code**: the first five missions are playable, the next ones are being written
- **Homelab**: setting up Prometheus and Grafana, with alerts to Telegram
- preparing for HashiCorp Certified: Terraform Associate

### Projects

#### [Mimikin](https://github.com/Raven632/Mimikin) · [live demo](https://raven632.github.io/Mimikin/demo/)

A self-hosted library for RPG Maker games. Upload the archive and play in the browser, phone included.

- saves stay on the server: start at the desk, finish on the phone
- games run on a separate origin, so their scripts can't touch the library
- more than 3600 automated tests
- my server installs new versions itself, checks that they start and rolls back if they don't

`Node.js` `React` `SQLite` `Redis` `Docker` `GitHub Actions`

#### [Proxmox lab](https://github.com/Raven632/proxmox-lab)

A 3-node Proxmox cluster that is managed through Git.

- a commit starts a Forgejo pipeline: Terraform creates the machines, Ansible sets them up
- Ceph storage, software-defined networks, one login for the services with authentik
- a Kubernetes cluster built by hand, then 30 broken setups repaired in K8sQuest

`Proxmox VE` `Ceph` `Terraform` `Ansible` `Forgejo` `MinIO` `Kubernetes`

<details>
<summary>How the lab is wired</summary>

```
                     ┌──────────────────────────┐
   git commit  ────► │  Forgejo (self-hosted)   │
                     │  CI/CD pipeline          │
                     └────────────┬─────────────┘
                                  │
                    ┌─────────────┴──────────────┐
                    ▼                            ▼
            ┌───────────────┐            ┌───────────────┐
            │   Terraform   │            │    Ansible    │
            │  (provision)  │            │  (configure)  │
            └───────┬───────┘            └───────┬───────┘
                    │                            │
                    │  state ──► MinIO (S3)      │
                    │                            │
                    ▼                            ▼
      ┌──────────────────────────────────────────────────┐
      │        Proxmox VE, 3-node HA cluster             │
      │        Ceph storage  ·  SDN  ·  PegaProx         │
      ├──────────────────────────────────────────────────┤
      │  VMs / CTs  ·  Fedora CoreOS  ·  Kubernetes      │
      │  authentik (SSO / OIDC)                          │
      └──────────────────────────────────────────────────┘
```

</details>

#### [City of Code](https://github.com/Raven632/City-of-Code)

A browser game that teaches Python: every solved task grows your own small city. We are a team of
three, I lead the project and write the backend.

- the players' code runs in the browser with Pyodide, never on our server
- every mission has hidden tests, and an endless loop is stopped after five seconds

`Flask` `SQLAlchemy` `JWT` `Phaser 3` `Docker`

#### Homelab

An old MacBook with Fedora that runs my apps around the clock.

- Ansible installs the services, secrets are encrypted with Ansible Vault
- web apps go out through a Cloudflare Tunnel behind a login, admin tools are reached over a VPN
- automatic deploys and nightly backups run as systemd timers
- an ESP32 switches a server on over Wake-on-LAN when I write to my Telegram bot

`Fedora` `Docker Compose` `Ansible` `systemd` `Cloudflare` `NetBird` `C++`
