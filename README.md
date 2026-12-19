<p align="center">
  <img src="./BANNER.jpg" alt="KERLIX — Open Source, Cybersecurity & DevOps" width="100%" />
</p>

  <p align="center">
  <img src="./typing-svg.svg" alt="Kerlix — Open Source, Cybersecurity & DevOps" />
</p>


<p align="center">
  <a href="https://x.com/kerlixos">
    <img src="https://img.shields.io/badge/X-@kerlixos-000000?style=flat-square&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="https://linkedin.com/company/kerlix">
    <img src="https://img.shields.io/badge/LinkedIn-Kerlix-0A66C2?style=flat-square" alt="LinkedIn" />
  </a>
  <a href="https://t.me/kerlixos">
    <img src="https://img.shields.io/badge/Telegram-@kerlixos-000000?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
</p>

---

### `$ whoami`

**Kerlix** is an independent technical hub focused on how Linux, containers, and open-source security tools actually run in production.

No surface-level theory — every repository here is built around reproducible, hardened setups you can audit and deploy.

### What You'll Find Here
- **Containers & Orchestration:** Hardened `docker-compose.yml` stacks, rootless setups, and Kubernetes security baselines (RBAC, NetworkPolicies).
- **Self-Hosting:** Production-ready Nextcloud, reverse proxies, Redis/DB tuning, and automated backups.
- **CI/CD & DevSecOps:** Secure GitLab pipelines, secret scanning, and container image hardening.
- **CyberSec Tooling:** Practical breakdowns, scripts, and configs for open-source security tools.

### Core Stack

<p>
  <img src="https://img.shields.io/badge/Linux-121318?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Docker-121318?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-121318?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitLab-121318?style=flat-square&logo=gitlab&logoColor=FC6D26" alt="GitLab" />
  <img src="https://img.shields.io/badge/Nextcloud-121318?style=flat-square&logo=nextcloud&logoColor=0082C9" alt="Nextcloud" />
  <img src="https://img.shields.io/badge/Nginx-121318?style=flat-square&logo=nginx&logoColor=009639" alt="Nginx" />
</p>

---

<p align="center">
  <sub>Built for SysAdmins, DevOps engineers, SecOps teams, and self-hosters.</sub>
</p>

### 50-Second Production Hardening Stack

Default configs are built for convenience, not production security. Watch the 4-layer **Kerlix** hardening walkthrough:

https://github.com/user-attachments/assets/24ded657-8f3c-4c57-a6b6-e96b862906bc

- **Docker:** [docker-hardening-baseline](https://github.com/KerlixOS/docker-hardening-baseline) — non-root (`101:101`), `--read-only`, `--cap-drop=ALL`, `--pids-limit`
- **Linux Host:** [linux-hardening-baseline](https://github.com/KerlixOS/linux-hardening-baseline) — key-only SSH, `PermitRootLogin no`, default-deny UFW, Fail2ban
- **Nginx Edge:** [nginx-hardening-baseline](https://github.com/KerlixOS/nginx-hardening-baseline) — `server_tokens off`, TLS 1.3 + HSTS, security headers, rate limiting
- **Kubernetes:** [k8s-pod-security-baseline](https://github.com/KerlixOS/k8s-pod-security-baseline) — `runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities, `RuntimeDefault` seccomp
