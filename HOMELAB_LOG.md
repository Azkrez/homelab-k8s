# Homelab & Kubernetes – Driftslogg

## 2026-11-22: Grundsetup, k3s & ArgoCD (App of Apps)

### Arkitektur & Miljö
- **Värddator:** Mac Mini (macOS) med **OrbStack** (dynamisk resursallokering).
- **VM:** Ubuntu (`k8s-node`) med `openssh-server` och `k3s` (`v1.37.2+k3s1`).
- **Nätverk & Åtkomst:** Tailscale installerat på både VM (`100.98.61.85`) och laptop.
- **Repo:** `~/projects/homelab-k8s` (GitHub: `homelab-k8s`).

### Viktiga konfigurationsval & lösningar
1. **k3s-installation:** Installerades med `--tls-san 100.98.61.85` (giltigt certifikat över Tailscale) och `--snapshotter=native` i `/etc/systemd/system/k3s.service.env` för att fungera med OrbStacks delade Linux-kärna.
2. **Fjärrstyrning från laptop:** `kubeconfig` hämtad till `~/.kube/config` på laptopen med server-IP satt till `https://100.98.61.85:6443`.
3. **ArgoCD:** Installerades i namespace `argocd` med `kubectl apply --server-side --force-conflicts`.
4. **App of Apps (`ApplicationSet`):** Konfigurerat i `bootstrap/appset.yaml`. Bevakar `apps/*` i repot och skapar automatiskt en ArgoCD-applikation samt ett eget namespace för varje ny undermapp.

### Aktiva tjänster & kommandon
- **ArgoCD UI:** Kör `kubectl port-forward svc/argocd-server -n argocd 8080:443` och öppna `https://localhost:8080` (användare: `admin`).
- **Testappar:**
  - `apps/demo-web` (`nginx:1.27-alpine`) -> `http://100.98.61.85:30080`
  - `apps/whoami` (`traefik/whoami`) -> `http://100.98.61.85:30081`

### Nästa steg (Att göra nästa gång)
- [ ] Sätta upp **Ingress (Traefik)** + **Tailscale MagicDNS** (eller lokal DNS) för att slippa NodePort-nummer.
- [ ] Deploya första riktiga nyttotjänsten (t.ex. dashboarden **Homepage**).
- [ ] Konfigurera **Cloudflare Tunnel (`cloudflared`)** för säker publik exponering av utvalda tjänster utan öppna portar i routern.
- [ ] Testa **PersistentVolumeClaims (PVC)** för tjänster som kräver lagring.
