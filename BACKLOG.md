# Homelab Kubernetes Backlog

Prioritized roadmap combining architecture recommendations and planned homelab milestones. Items are ordered by dependency so security, repo structure, and networking are in place before deploying real or stateful workloads.

---

## P0 — Foundation & Security (Before Real Apps)

- [ ] **Set up GitOps-friendly secrets management**
  - Choose and deploy a secrets solution before committing any app requiring tokens or passwords:
    - **Sealed Secrets (`kubeseal`)** — simplest cluster-side setup (remember to back up the sealing key off-cluster).
    - **SOPS + `age`** — great for encrypting/decrypting locally without cluster dependency.
    - **External Secrets Operator** — ideal if using 1Password, Bitwarden, or Infisical.
  - **Done when:** A test secret can be safely stored encrypted in Git and decrypted into a Kubernetes `Secret` via ArgoCD.

- [ ] **Review repository visibility & OPSEC**
  - Decide whether `homelab-k8s` stays public or moves to a private repository (with a read-only GitHub deploy key or PAT configured in ArgoCD).
  - If keeping it public, avoid recording internal Tailscale IPs or private network topology in documentation files (e.g., `HOMELAB_LOG.md`).
  - **Done when:** Repo visibility policy is decided and ArgoCD sync works under that setup.

- [ ] **Split `infrastructure/` from `apps/` and self-manage `bootstrap/`**
  - Add a root ArgoCD `Application` pointing to `bootstrap/` so changes to `bootstrap/appset.yaml` are automatically reconciled.
  - Introduce an `infrastructure/` directory (with its own `ApplicationSet` or ArgoCD sync waves) for cluster-level components (`sealed-secrets`, `cloudflared`, Traefik config, monitoring), keeping `apps/` strictly for end-user workloads.
  - **Done when:** Updating `bootstrap/appset.yaml` in Git auto-syncs in ArgoCD, and platform services live separately from user apps.

---

## P1 — Networking & Workload Standards

- [ ] **Configure Traefik Ingress + Tailscale MagicDNS (or local DNS)**
  - Set up clean internal hostnames routed through k3s's built-in Traefik Ingress controller instead of accessing services by `NodePort`.
  - Optionally add TLS certificates (via `cert-manager` or Tailscale HTTPS).
  - **Done when:** Existing test apps are reachable via friendly hostnames over Tailscale without port numbers.

- [ ] **Harden baseline app manifests (`demo-web` & `whoami`)**
  - Switch `apps/demo-web/deployment.yaml` and `apps/whoami/deployment.yaml` Services from `NodePort` (`30080`, `30081`) to `ClusterIP`.
  - Pin all container image tags (replace unpinned `traefik/whoami` with an explicit version tag).
  - Add `resources.requests` and `resources.limits` to prevent a single pod from starving the VM or causing OOM kills.
  - Add `readinessProbe` and `livenessProbe` to both deployments.
  - Add non-root `securityContext` defaults (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`) where supported (e.g., `nginxinc/nginx-unprivileged`).
  - **Done when:** Both apps serve traffic via Ingress with pinned tags, probes, resource limits, and hardened security contexts.

- [ ] **Deploy Cloudflare Tunnel (`cloudflared`)**
  - Deploy `cloudflared` under `infrastructure/cloudflared` using the P0 secrets setup for the tunnel token.
  - Expose only explicitly selected services publicly without opening ports on the home router.
  - **Done when:** A chosen test service is securely reachable via a public Cloudflare domain while internal-only services remain private.

---

## P2 — Real Workloads & Stateful Storage

- [ ] **Deploy first utility service (Homepage dashboard)**
  - Add `apps/homepage` (using Kustomize or a Helm umbrella chart if helpful to reduce raw YAML boilerplate).
  - Route it via Traefik Ingress (private over Tailscale).
  - **Done when:** Homepage is running, synced by ArgoCD, and accessible via its internal hostname.

- [ ] **Validate PersistentVolumeClaims (PVCs) & set up backups**
  - Test k3s's default `local-path-provisioner` with a sample stateful workload to confirm persistence across pod restarts.
  - Implement an automated off-node backup job (e.g., `restic`, **VolSync**, or **Velero** to S3/Backblaze B2 or local NAS) covering PVC data and any cluster encryption keys.
  - **Done when:** A PVC survives pod recreation and a backup + restore drill has been verified.

---

## P3 — Automation, Observability & Maintenance

- [ ] **Add CI manifest validation (GitHub Actions)**
  - Add a workflow running `kubeconform` (Kubernetes schema validation) and `yamllint` on pushes and pull requests to catch errors before ArgoCD tries to sync `HEAD`.
  - **Done when:** Invalid YAML or bad Kubernetes specs fail CI automatically.

- [ ] **Add lightweight observability & disk monitoring**
  - Set up basic resource and disk usage visibility (e.g., Beszel, Uptime Kuma, or a lightweight Prometheus/Grafana stack) with alerts for memory pressure and VM disk space.
  - Especially important while running k3s with `--snapshotter=native`, which duplicates image layers on disk.
  - **Done when:** Node CPU, RAM, and disk usage are visible on a dashboard with basic alerting.

- [ ] **Automate image & chart version updates**
  - Enable Renovate (or Dependabot) to open PRs automatically whenever pinned container tags or Helm charts have new releases.
  - **Done when:** Renovate detects pinned tags in `apps/` and `infrastructure/` and opens update PRs.

- [ ] **Re-evaluate containerd `--snapshotter=native` on OrbStack**
  - Periodically check whether newer OrbStack/k3s versions support `overlayfs` or `fuse-overlayfs` to avoid full layer duplication and speed up image pulls.
  - **Done when:** Confirmed either a supported CoW snapshotter migration or documented why `native` remains required.

