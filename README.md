# k8s infrastructure

## Introduction

This repository contains the infrastructure configuration for my Kubernetes cluster, including all the manifests and documentation.

### Hardware

```mermaid
flowchart LR
    Internet(["Internet"])

    subgraph BHS["Beauharnois, Canada"]
        DED["<b>Worker Node</b><br/>apps and their data<br/><small>8 threads<br/>64 GB RAM<br/>2×8 TB HDD</small><br/>"]
        VPS["<b>VPS</b><br/>control plane<br/><small>2 vCPU<br/>4 GB RAM<br/>40 GB NVMe</small><br/>"]
    end

    subgraph TOR["Toronto, Canada"]
        S3[("<b>OVH Object Storage</b><br/>backups<br/>")]
    end

    subgraph USW["US West"]
        B2[("<b>Backblaze B2</b><br/>encrypted copy<br/>")]
    end

    Internet -->|HTTPS| DED
    DED <-->|WireGuard tunnel| VPS
    DED -->|nightly| S3
    DED -->|nightly| B2

    %% empty: keeps GitHub's zoom buttons off Backblaze
    B2 ~~~ space["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    style space fill:none,stroke:none
```

This cluster hosts personal services as well as the tools of my freelance business. All applications run on the main worker node, while the control plane runs on a separate VPS. This allows the worker node to be replaced without rebuilding the cluster, while the control plane’s NVMe storage keeps etcd fast. The cost of this setup is roughly $60/month at OVH, and less than $10 at Backblaze.

### Access

The firewall lets in only SSH and web traffic, then Caddy decides who reaches which site.

```mermaid
flowchart TB
    internet(["Internet"])

    fw["<b>Firewall</b>"]
    caddy["<b>Caddy</b>"]

    admin["<b>Admin tools</b><br/>Argo CD, pgAdmin"]
    private["<b>Private apps</b><br/>Monica, Paperless, Grafana…"]
    mcp["<b>MCP servers</b><br/>Monica, Lunch Money,<br/>Immich, Paperless"]
    public["<b>Public apps</b><br/>websites, Plex, Immich…"]

    internet --> fw
    fw -->|only me: SSH| admin
    fw -->|HTTPS| caddy
    caddy -->|only me: tinyauth| private
    caddy -->|only Claude: IPs + token| mcp
    caddy -->|everyone| public
```

### 🦙 Acknowledgment

[Sylvain Nérisson](https://people.epfl.ch/sylvain.nerisson) gave so much of his time to help me make the right design choices for this cluster, for which I’m incredibly grateful.

## 🚀 Apps

One namespace per kind of app, one ArgoCD app per folder of `cluster-manifests/<namespace>/`:

| Namespace | What runs there |
|---|---|
| `pro` | my freelance work: androz2091.fr, Invoice Ninja, Umami, Haste, Diswho, slash-commands-gui, flepguessr, AndrozDev bot |
| `home` | personal: Vaultwarden, Immich, Paperless, FileBrowser, AirTrail, Bonds, Monica, Mealie, Shlink, TimeTagger, PDFDing, changedetection, Lunch Money MCP, Immich MCP, Paperless MCP, tinyauth |
| `sushiflix` | media: Plex, Jellyfin, Radarr, Sonarr, qBittorrent, SABnzbd, Tautulli, Overseerr, h5ai |
| `db` | the shared PostgreSQL, pgAdmin |
| `workflows` | Harbor (the private image registry) |
| `monitoring` | kube-prometheus-stack (Prometheus, Alertmanager, Grafana), Loki, Alloy, Alertgram (alerts to Telegram) |

## 📜 Wiki


### Backups

- 1 local snapshot of each volume every 30 minutes. Retained for 24 hours.
- 1 offsite backup (S3) of each volume every night. Retained for 30 days.
- 1 `pg_dump` of every Postgres database every night ([below](#postgres-backups)). Retained for 30 days.
- 1 etcd snapshot every 6 hours ([below](#etcd-snapshots)). Retained for 3 days on the VPS, and 90 days at Backblaze.
- 1 encrypted copy of all the volume backups at Backblaze every night ([below](#offsite-copy)). What is deleted or replaced stays there for 90 days.

Movies and TV shows are not backed up, considered as non-critical data.

### Postgres backups

On top of the Longhorn backups of its volume, a [CronJob](./cluster-manifests/db/postgres/pgdump-cronjob.yaml) dumps every database and the roles at 03:30 UTC, encrypts them with rclone crypt and uploads them to the OVH bucket `pgdumps` (Toronto). A dump restores one database alone, and into a newer Postgres.

Set up once: the bucket, owned by `backups-admin` (its key only in the password manager), with a 30-day compliance object lock and an expiry rule at 31 days (S3 API only); the user `pgdumps-upload`, allowed only `s3:PutObject` on `pgdumps/*`; `s3:GetObject` on `pgdumps/*` for `backups-admin` (OVH gives each object to the user that uploaded it: the bucket owner can only list them); and the Secret `pgdump-secrets` in `db`, [sealed](#sealed-secrets) like the others. Keep both crypt passwords in the password manager: without them the dumps can't be read.

```yaml
stringData:
  RCLONE_CONFIG_OVH_ACCESS_KEY_ID: …
  RCLONE_CONFIG_OVH_SECRET_ACCESS_KEY: …
  RCLONE_CONFIG_PGDUMPS_PASSWORD: …    # output of: rclone obscure '<password>'
  RCLONE_CONFIG_PGDUMPS_PASSWORD2: …   # output of: rclone obscure '<salt>'
```

Restore a database from the Mac (`brew install rclone`, the `RCLONE_CONFIG_*` variables of the CronJob, and the `backups-admin` key):

```sh
rclone lsd pgdumps:
rclone copy pgdumps:<date>/<db>.dump .
k -n db cp <db>.dump <postgres pod>:/tmp/
k -n db exec <postgres pod> -- pg_restore -U postgres --clean --if-exists -d <db> /tmp/<db>.dump   # replaces its content
```

Immich has its own Postgres (`immich-db`), which this job doesn't see: Immich dumps it every night at 02:00 UTC into `backups/`, on its library volume. Before a major version, stop the server, take one more and check that it reads back (done for 4.0.1). There is no downgrade: going back means restoring it.

```sh
k -n home scale deploy/immich-server --replicas=0
k -n home exec immich-db-0 -- pg_dump -Fc -U immich immich | k -n home exec -i backup-immich-mnt-lib-pod -- sh -c 'cat > /mnt/library/backups/before-<version>.dump'
k -n home exec backup-immich-mnt-lib-pod -- cat /mnt/library/backups/before-<version>.dump | k -n home exec -i immich-db-0 -- pg_restore -f /dev/null   # silent when the dump is whole
argocd app sync immich   # deploys the new version and starts the server again
```

When a release changes the search models, as 4.0 did, index the photos again: Administration > Job Queues > Smart Search > All.

### etcd snapshots

etcd holds everything the cluster knows that isn't in git: hand-made Secrets, PV bindings, Longhorn's volume list. A [CronJob](./cluster-manifests/kube-system/etcd-snapshot/cronjob.yaml) on the VPS saves it every 6 hours and keeps 3 days of copies in `/var/lib/etcd-snapshots` (root only: a snapshot holds every Secret in clear). It also encrypts each one with rclone crypt and uploads it to [Backblaze](#offsite-copy), always as `etcd/etcd.db`: Backblaze keeps the previous ones for 90 days. Its image is kubeadm's etcd one: after a Kubernetes upgrade, set it to the new `sudo crictl ps --name '^etcd$' -o yaml | grep image:`.

Restore, on the VPS (the API is down until the last step; without the VPS's own copies, take one from [Backblaze](#offsite-copy)). `etcdutl` comes from the release of the server's version:

```sh
curl -LO https://github.com/etcd-io/etcd/releases/download/v3.6.6/etcd-v3.6.6-linux-amd64.tar.gz
echo "887afaa4a99f22d802ccdfbe65730a5e79aa5c9ce2c8799c67e9d804c50ecedb  etcd-v3.6.6-linux-amd64.tar.gz" | sha256sum -c
tar xzf etcd-v3.6.6-linux-amd64.tar.gz etcd-v3.6.6-linux-amd64/etcdutl
sudo mkdir /root/manifests.off && sudo mv /etc/kubernetes/manifests/*.yaml /root/manifests.off/   # stops etcd and the control plane
sudo mv /var/lib/etcd /var/lib/etcd.before-restore
# --bump-revision/--mark-compacted: controllers and kubelets resync instead of trusting their watch caches
sudo ./etcd-v3.6.6-linux-amd64/etcdutl snapshot restore <snapshot.db> --data-dir /var/lib/etcd \
  --name vps-ab240c42 --initial-cluster vps-ab240c42=https://10.8.0.1:2380 --initial-advertise-peer-urls https://10.8.0.1:2380 \
  --bump-revision 1000000000 --mark-compacted
sudo mv /root/manifests.off/*.yaml /etc/kubernetes/manifests/
```

### Offsite copy

The key Longhorn uses at OVH is in the cluster and can delete every backup. So a [CronJob](./cluster-manifests/kube-system/offsite-copy/cronjob.yaml) copies the bucket `longhornbackups` to another provider at 08:00 UTC, encrypted with rclone crypt: the private Backblaze bucket `androz2091-cluster-backups` (US West). The cluster's key there can add files but not delete them: a deletion only hides the file, and Backblaze removes it 90 days later (`Lifecycle Settings` > `Keep prior versions for 90 days`). More than 50,000 deletions in one night stop the job and send an alert.

Set up once. The web console only makes keys that can also delete, so create the cluster's key with the master application key, then forget that one:

```sh
brew install b2-tools
b2 account authorize   # asks for the master key's keyID and applicationKey
b2 key create --bucket androz2091-cluster-backups cluster listBuckets,listFiles,readFiles,writeFiles
b2 account clear
```

It goes with the two crypt passwords into the Secret `offsite-copy-secrets` in `kube-system`, [sealed](#sealed-secrets) like the others. Keep all four in the password manager: without the crypt passwords the copy can't be read.

```yaml
stringData:
  RCLONE_CONFIG_B2_ACCOUNT: …            # keyID
  RCLONE_CONFIG_B2_KEY: …                # applicationKey
  RCLONE_CONFIG_OFFSITE_PASSWORD: …      # output of: rclone obscure '<password>'
  RCLONE_CONFIG_OFFSITE_PASSWORD2: …     # output of: rclone obscure '<salt>'
```

Read it from the Mac, with the `RCLONE_CONFIG_B2_*` and `RCLONE_CONFIG_OFFSITE_*` variables of the CronJob:

```sh
rclone copy offsite:etcd/etcd.db .
rclone copy offsite:longhorn <an S3 remote>:<new bucket>   # then set it as Longhorn's backup target and restore from there
# as it was before an attack: add --b2-version-at "2026-12-30 07:00:00" (UTC)
```

### Admin access

`kubectl`, `helm`, `k9s` and `argocd` run on my laptop. The API server only listens on the WireGuard link (`10.8.0.1:6443`), so [`admin/k8s.zsh`](./admin/k8s.zsh) opens an SSH tunnel to the VPS whenever a command needs it (local port 16443) and uses its own kubeconfig, `~/.kube/k8s-infrastructure.yaml`. `kubectl port-forward` then opens ports on the Mac directly.

```sh
brew install kubernetes-cli helm kubeseal argocd
echo "source $PWD/admin/k8s.zsh" >> ~/.zshenv && source ~/.zshenv
k8s-login # personal admin certificate signed by the cluster CA, valid 1 year: run again to renew
k get pods -A
argocd app sync <app>   # ArgoCD in core mode: no ArgoCD login, same certificate
```

The certificate is named after the laptop user (`CN=$USER`, no group) and gets its rights from its own binding, created once per person. Kubernetes can't revoke a certificate: deleting the binding cuts off a lost laptop without touching the control plane's `admin.conf`.

```sh
ssh -i ~/.ssh/mbp2024 debian@148.113.245.134 "sudo kubectl --kubeconfig /etc/kubernetes/admin.conf create clusterrolebinding admin-$USER --clusterrole=cluster-admin --user=$USER"
k delete clusterrolebinding admin-<user>   # revoke
```

### Postgres roles

Each app in the shared `db/postgresql` connects with its own role, scoped to its own database(s). Never use the `postgres` superuser from a workload.

| Role        | Used by |
|-------------|---------|
| `bots`      | No app any more: the databases of the Discord bots shut down in December 2026 |
| `haste`     | `pro/haste-server` |
| `umami`     | `pro/umami-analytics` |
| `monica`    | `home/monica` |
| `monica_v6` | `home/monica-v6` |
| `mealie`    | `home/mealie` |
| `shlink`    | `home/shlink` |
| `paperless` | `home/paperless` |
| `bonds`     | `home/bonds` |

### Sealed secrets

Secrets are committed encrypted with the controller's public key, [`sealed-secrets.crt`](./sealed-secrets.crt). Write a plain `Secret` in `secrets.yaml` (gitignored) with its `namespace` set, since the sealed version only opens there, then seal it:

```sh
kubeseal --scope namespace-wide --cert "$(git rev-parse --show-toplevel)/sealed-secrets.crt" -o yaml < secrets.yaml > sealed-secrets.yaml
```

Onechart's `sealedFileSecrets` take a raw value, sealed `cluster-wide`:

```sh
kubeseal --scope cluster-wide --cert "$(git rev-parse --show-toplevel)/sealed-secrets.crt" --raw --from-file=config.json
```

The private key only exists in the cluster (`kube-system/sealed-secrets-customkeys`) and in etcd snapshots, so keep a copy outside: without it, a rebuilt cluster can't open any secret in git. Export every key the controller holds (mode 600, never in the repo):

```sh
(umask 077; kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o json | jq '{apiVersion: "v1", kind: "List", items: [.items[] | {apiVersion, kind, type, data, metadata: {name: .metadata.name, namespace: .metadata.namespace, labels: .metadata.labels}}]}' > ~/cluster-backup/sealed-secrets-keys-$(date +%F).json)
```

Reading a secret back: `kubeseal --recovery-unseal --recovery-private-key ~/cluster-backup/sealed-secrets-keys-<date>.json -o yaml < sealed-secrets.yaml`.

### Port forward (to a service or a pod)

```sh
kubectl -n somenamespace port-forward svc/someservice host-port:cluster-port
```

### Internal-only services (port-forward to access)

Cluster-admin and DB-direct services that stay off the public internet. Port-forward them locally to access:

| Service | URL after forwarding | Command |
|---|---|---|
| Argo CD | http://localhost:8080 | `kubectl -n argocd port-forward svc/argocd-server 8080:80` |
| pgAdmin | http://localhost:8081 | `kubectl -n db port-forward svc/pgadmin-pgadmin4 8081:80` |

### Claude connectors (MCP)

claude.ai, on the phone too, can use four servers of this cluster: Monica (its own `/mcp`), [Lunch Money](./cluster-manifests/home/lunchmoney-mcp/deployment.yaml), [Immich](./cluster-manifests/home/immich-mcp/deployment.yaml) and [Paperless](./cluster-manifests/home/paperless-mcp/deployment.yaml). Caddy opens these routes to Claude's addresses only (`from_claude` in the [`Caddyfile`](./Caddyfile)), and each server also wants a token, granted once on a page behind tinyauth. claude.ai remembers a server's tools for hours: after an update that adds some, open the connector on claude.ai, then the three-dot menu > Refresh tools list.

Lunch Money, set up once: a DNS record, the Secret `lunchmoney-mcp-secrets` in `home`, [sealed](#sealed-secrets), then `https://lunchmoney-mcp.androz2091.fr/mcp` as a custom connector on claude.ai. On the page that opens, type `MCP_LIMITED_TOKEN`: Claude can then read everything and sort it (categories, tags, notes, splits, budgets), but not change an amount, a date or an account, nor delete a transaction.

```yaml
stringData:
  LUNCHMONEY_API_TOKEN: …   # https://my.lunchmoney.app/developers
  MCP_AUTH_TOKEN: …         # openssl rand -base64 36. Signs the tokens and gives full access: never type it on the page
  MCP_LIMITED_TOKEN: …      # openssl rand -base64 36. Keep it in the password manager
```

A new `MCP_AUTH_TOKEN` disconnects every Claude at once.

Immich, set up once: a DNS record, the Secret `immich-mcp-secrets` in `home`, [sealed](#sealed-secrets) (only `IMMICH_MCP_SECRET`, from `openssl rand -base64 48`), then `https://immich-mcp.androz2091.fr/mcp` as a custom connector on claude.ai. On the page that opens, paste an Immich API key (Account Settings > API Keys) with only `asset.read`, `asset.view`, `asset.statistics`, `album.read`, `person.read` and `tag.read`, plus `asset.delete` to let Claude move photos to the trash, and `album.create`, `album.update`, `albumAsset.create` and `albumAsset.delete` to let it make, rename and fill albums, and take photos out. It asks first, once per batch, to take photos away or to change an album other people see. It never deletes a photo for good, but one taken out of a shared album loses the comments and likes it got there. The server refuses a key that can do more. The key is stored nowhere here: Claude's token carries it, encrypted, for a year at most. To disconnect Claude, delete the key in Immich.

Paperless, set up once: a DNS record, the Secret `paperless-mcp-secrets` in `home`, [sealed](#sealed-secrets) (only `MCP_OAUTH_STATE_KEY`, from `openssl rand -base64 48`), then `https://paperless-mcp.androz2091.fr/mcp` as a custom connector on claude.ai. The page that opens signs in through tinyauth, as Paperless does. Claude can then read what that account sees, and change nothing (`PAPERLESS_READ_ONLY`). It asks to sign in again after 30 days. To disconnect every Claude at once, change `MCP_OAUTH_STATE_KEY`.

### Enter a pod

```sh
kubectl -n somenamespace exec --stdin --tty somepod -- /bin/bash
```

### Preview manifests created by Helm charts

```sh
helm template my-app repo-url/app -f values.yaml
```

Same for a `kustomization.yaml`. kubectl's kustomize still expects Helm 3 (it calls a flag Helm 4 removed), so point it at one. The onechart apps read the chart and its shared values from [`charts/`](./charts), outside their folder, hence the load restrictor (ArgoCD runs with the same options):

```sh
brew install helm@3   # once, next to Helm 4
kubectl kustomize --enable-helm --load-restrictor LoadRestrictionsNone --helm-command "$(brew --prefix helm@3)/bin/helm" .
```

`charts/onechart` is onechart 0.70.0, vendored from [gimlet-io/onechart](https://github.com/gimlet-io/onechart/tree/v0.70.0/charts/onechart) (Apache-2.0, archived; its Helm repository is gone). [`charts/onechart-common-values.yaml`](./charts/onechart-common-values.yaml) holds what the apps share; each `kustomization.yaml` only keeps its own values.

#### Disable backups for a specific volume

Every volume is in Longhorn's `default` group (snapshots + nightly offsite backups). To leave one out (media, other data that can be lost), label its PVC in git:

```yaml
labels:
  recurring-job-group.longhorn.io/nobackup: enabled
  recurring-job.longhorn.io/source: enabled
```

### Expand a Longhorn volume

Raise the size in the PVC in git and sync it first: expanding in the Longhorn UI alone makes the next sync fail with `Forbidden: field can not be less than previous value`. Then scale its workloads to 0 and expand the volume in the Longhorn UI (port-forward, [above](#install-longhorn)).

### Add a TimeTagger user

Generate a `user:hash` pair on <https://timetagger.app/cred>. ⚠️ The page escapes `$` as `$$` for docker-compose: use a single `$` here (`$2a$08$...`, 60 characters), or the login fails.

Append it (comma-separated) to `TIMETAGGER_CREDENTIALS` in `cluster-manifests/home/timetagger/secrets.yaml`, [seal the secret](#sealed-secrets), merge, then restart the pod once ArgoCD has synced (env vars are only read at startup):

```sh
kubectl -n home rollout restart deploy/timetagger
```

### Sign-in (tinyauth)

One account for all the apps: a password, then a one-time code. Both are in `TINYAUTH_AUTH_USERS`, as `user:hash:secret` (without the third part, no code is asked). A login lasts 7 days.

New phone: read the current entry, give its first two parts to tinyauth's own tool, scan the QR code, and keep the new entry it prints.

```sh
kubectl -n home get secret tinyauth-secrets -o jsonpath='{.data.TINYAUTH_AUTH_USERS}' | base64 -d
docker run --rm --log-driver none ghcr.io/tinyauthapp/tinyauth:v5.2.0 totp generate --user '<user>:<hash>'
```

[Seal it](#sealed-secrets) in `cluster-manifests/home/tinyauth/sealed-secrets.yaml`, merge, then:

```sh
argocd app sync tinyauth
kubectl -n home rollout restart deploy/tinyauth   # env vars are only read at startup
```

### Setup Sushiflix

The Plex server has to be accessed locally to be claimed. Use port forwarding to access it first. Then we need to specify the custom domain name in the server network settings (advanced), and specify `plex.androz2091.fr`. Otherwise it will try to load data from `server-ip:32400` or even `cluster-ip:32400` which is not securely accessible.

### View logs

Logs are collected by Alloy (a DaemonSet on both nodes, replacing Promtail since #149) into Loki, and can be accessed via the dashboard available at [grafana/loki-dashboard.json](./grafana/loki-dashboard.json).

⚠️ Onechart labels all its apps with `onechart` so we have to differentiate them using the `instance` label.

## ⚒️ Setup

### Create the k8s cluster

```sh
apt update && sudo apt upgrade -y
apt-get install -y software-properties-common curl jq
```

Turn off swap.

```sh
swapoff -a   # Ansible then comments the swap lines out of /etc/fstab, so it stays off after a reboot
```

Prepare the node with Ansible. Always `--check --diff` first. Tasks are idempotent so a second run must report `changed=0`.

```sh
brew install ansible
ansible -i ansible/inventory.ini all -m ping 
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yaml --check --diff
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yaml --diff
```

Create the cluster from [`kubeadm/cluster-config.yaml`](./kubeadm/cluster-config.yaml), copied to the node first. It is the configuration the cluster stores in its `kubeadm-config` ConfigMap, keep the two identical. Each node then gets its own `/24` of the pod network `10.244.0.0/16`.

```sh
kubeadm init --config cluster-config.yaml --upload-certs
```

Configure kubectl CLI to connect to the cluster.

```sh
export KUBECONFIG=/etc/kubernetes/admin.conf
```

To add a node, run the playbook on it, then `kubeadm join` it with a fresh token from the control plane (`kubeadm token create --print-join-command`). A new control plane node only gets its taint at the end of the join: clean up the DaemonSet pods that landed on it meanwhile.

### Install a CNI plugin

Flannel gives each pod an IP and carries pod traffic between the nodes, through the WireGuard tunnel (`--iface=wg0`; it takes the MTU from `wg0` by itself: 1370). The flag goes into the manifest before applying it, so an upgrade never rolls the pods out without it:

```sh
curl -sL https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml |
  sed 's/^        - --kube-subnet-mgr$/&\n        - --iface=wg0/' > kube-flannel.yml
kubectl apply -f kube-flannel.yml
```

Upgrading from 0.25.x: 0.26 added `k8s-app: flannel` to the DaemonSet's selector, which can't change in place. Label the running pods, delete only the DaemonSet, then apply: the new DaemonSet adopts the pods and replaces them one node at a time (done on 2026-12-03, 0.25.6 → 0.28.11):

```sh
kubectl -n kube-flannel label pod -l app=flannel k8s-app=flannel
kubectl -n kube-flannel delete ds kube-flannel-ds --cascade=orphan
kubectl apply -f kube-flannel.yml
```

### Enforce NetworkPolicies

Flannel carries the traffic but ignores NetworkPolicies. [kube-network-policies](https://github.com/kubernetes-sigs/kube-network-policies) (here v1.2.0) enforces them on each node:

```sh
curl -sL https://raw.githubusercontent.com/kubernetes-sigs/kube-network-policies/a666eff73bb31b6957c18595f00670d38694394e/install.yaml |
  sed 's/^        - --v=2$/&\n        - --fail-open=false/' > kube-network-policies.yml
kubectl apply -f kube-network-policies.yml
```

`--fail-open=false`: by default, a pod that opens thousands of connections at once gets some of them through. In return, if the controller crashes, the pods that have a policy refuse new connections until it restarts. Open connections, the volumes and the other pods carry on.

A pod without a policy stays open to the whole cluster, so an app whose only login is tinyauth needs one ([Radarr's](./cluster-manifests/sushiflix/radarr/networkpolicy.yaml)). It then only accepts what the policy lists:

- **Caddy** comes from the node's public IP (`54.39.102.76/32`), not from a pod: without it in the policy, the site goes down.
- **root on the node** always gets in (health checks, the volumes' iSCSI), and so does `kubectl port-forward`.

What it refused, with the pod that tried:

```sh
kubectl -n kube-system logs -l app=kube-network-policies --tail=-1 | grep 'verdict="deny"'
```

To remove it:

```sh
kubectl delete -f kube-network-policies.yml
nft delete table inet kube-network-policies   # on each node, only if it was crashing: otherwise it cleans up by itself
```

### Install Caddy

Caddy takes the public traffic on `ns561436` and proxies each site to its Service (`*.svc.cluster.local`, resolved by CoreDNS through the host's DNS). Its apt repository, once:

```sh
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
```

The playbook installs it, puts the repo's [`Caddyfile`](./Caddyfile) in `/etc/caddy` (validated first) and runs `caddy.service`, which reloads on change. After editing the `Caddyfile`:

```sh
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yaml --tags caddy --diff
```

### Install Sealed Secrets

```sh
helm repo add sealed-secrets https://bitnami.github.io/sealed-secrets
helm repo update
helm install sealed-secrets sealed-secrets/sealed-secrets --namespace kube-system --create-namespace --version 2.22.0
```

The secrets in git only open with the existing key (public half: [`sealed-secrets.crt`](./sealed-secrets.crt)). Restore the [backup](#sealed-secrets), then restart the controller so it loads it:

```sh
kubectl apply -f ~/cluster-backup/sealed-secrets-keys-<date>.json
kubectl -n kube-system rollout restart deploy/sealed-secrets
```

A brand-new key is only for a cluster with no secret yet: [bring your own certificate](https://github.com/bitnami-labs/sealed-secrets/blob/main/docs/bring-your-own-certificates.md), label it `sealedsecrets.bitnami.com/sealed-secrets-key=active` and commit its public half as `sealed-secrets.crt`.

### Install ArgoCD

```sh
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd --namespace argocd --create-namespace --values https://raw.githubusercontent.com/Androz2091/k8s-infrastructure/main/argocd-values.yaml --version 10.20.4
```

Get ArgoCD password.

```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### Install Longhorn

```sh
apt-get install open-iscsi -y
helm repo add longhorn https://charts.longhorn.io
helm repo update
helm install longhorn longhorn/longhorn --namespace longhorn-system --create-namespace --version 1.13.1 --set persistence.defaultClassReplicaCount=1
kubectl apply -f storage/longhorn-network-policies.yaml
```

The chart's NetworkPolicies only let Longhorn's own pods in. The ones in `storage/` add Prometheus and the node, and close the UI, which gives the whole API without a login: any pod could delete the volumes and their backups.

`defaultClassReplicaCount=1`: one node, so one copy per volume (the chart default is 3). Upgrades go one minor at a time (Longhorn refuses to skip one, and there is no downgrade; `--reuse-values` would keep the old images), then every volume moves to the new engine, since the next minor only live-upgrades engines of the previous one (#96):

```sh
V=1.14.0   # the next one
helm repo update longhorn
helm upgrade longhorn longhorn/longhorn --namespace longhorn-system --version $V --set persistence.defaultClassReplicaCount=1 --timeout 15m
# the engine image as Longhorn names it (1.10+ adds a docker.io/ prefix), once its state is "deployed"
E=$(kubectl -n longhorn-system get engineimages.longhorn.io -o json | jq -r --arg v ":v$V" '.items[] | select(.spec.image|endswith($v)) | .spec.image')
# one volume at a time, smallest first; live: the apps keep running. A detached volume switches offline at once
for v in $(kubectl -n longhorn-system get volumes.longhorn.io -o json | jq -r --arg e $E '.items | sort_by(.spec.size|tonumber)[] | select(.spec.image != $e) | .metadata.name'); do
  s=$(kubectl -n longhorn-system get volumes.longhorn.io $v -o jsonpath='{.status.state}')
  kubectl -n longhorn-system patch volumes.longhorn.io $v --type merge -p "{\"spec\":{\"image\":\"$E\"}}"
  want="$E healthy"; [ "$s" = attached ] || want="$E unknown"
  until [ "$(kubectl -n longhorn-system get volumes.longhorn.io $v -o jsonpath='{.status.currentImage} {.status.robustness}')" = "$want" ]; do sleep 5; done; echo "$v done"
done
```

(optional) forward the Longhorn UI to the host.

```sh
kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80
```

Longhorn keeps every volume in `/var/lib/longhorn` on the node, so that disk is the cluster's storage.

### Execute bootstrap application

```sh
kubectl apply -f https://raw.githubusercontent.com/Androz2091/k8s-infrastructure/main/bootstrap-app.yaml
```

### Use k8s cluster DNS on the host

Disable `systemd-resolved` if it's running.

```sh
sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved.service
mv /etc/resolv.conf /etc/resolv.conf.bak
```

* update `/etc/resolv.conf` as follows (CoreDNS first: the resolver only tries the next server on a timeout, not on "no such name"):
```sh
nameserver 10.96.0.10
nameserver 8.8.8.8
```

Now we also need to update the cluster DNS so it does not loop back to the host.

* dump the current CoreDNS config:
```sh
kubectl -n kube-system get configmap coredns -o yaml > coredns_patched_dns.yaml
```

* edit the `coredns_patched_dns.yaml` file and add the following line to the `Corefile`:
```
forward . 1.1.1.1 8.8.8.8 {
	max_concurrent 1000
}
```

* then apply the changes by running:
```sh
kubectl apply -f coredns_patched_dns.yaml
```

### Create a secret to pull from Harbor

Do not forget the `\` before the `$` in the username.

```sh
kubectl -n <namespace> create secret docker-registry regcred --docker-server=harbor.androz2091.fr --docker-username="robot\$name" --docker-password="secret_token"
```

### Harbor garbage collection

Deleting a repository only removes its manifests: its layers stay on the `harbor-registry` volume until garbage collection deletes the ones no image uses any more. It runs weekly (Administration → Clean Up, Sunday 00:00 UTC), with "untagged artifacts" and "remove tag files" off. Set in the UI on 2026-12-04; it lives in Harbor's database, not in git, so set it again after a reinstall.

### Configure Longhorn backups (OVH Object Storage)

Longhorn UI > `Settings` > `Backup Target`: `s3://longhornbackups@ca-east-tor/` (bucket `longhornbackups`, OVH region Toronto), credential secret `s3-secret`:

```sh
kubectl -n longhorn-system create secret generic s3-secret --from-literal=AWS_ACCESS_KEY_ID=<access_key> --from-literal=AWS_SECRET_ACCESS_KEY=<secret_key> --from-literal=AWS_ENDPOINTS=https://s3.ca-east-tor.io.cloud.ovh.net/ --from-literal=VIRTUAL_HOSTED_STYLE=true
```

A **snapshot** is the state of a volume at a point in time, stored in the cluster. A **backup** is a snapshot copied out of the cluster, to the backup target.

### Reboot a node

kubelet's own configuration is the cluster's `kubelet-config` ConfigMap, mirrored in [`kubeadm/kubelet-config.yaml`](./kubeadm/kubelet-config.yaml). On a shutdown it stops the pods by priority (apps, then Longhorn, then the network), so a plain reboot is clean: the apps come back by themselves, Caddy too (`caddy.service`). After changing the file:

```sh
kubectl -n kube-system patch cm kubelet-config --type merge -p "$(jq -n --rawfile k kubeadm/kubelet-config.yaml '{data: {kubelet: $k}}')"
sudo kubeadm upgrade node phase kubelet-config && sudo systemctl restart kubelet   # on each node; running pods stay
systemd-inhibit --list | grep kubelet   # "shutdown … delay": the lock that makes a reboot wait for the pods
```

After a restart of `ns561436` (every site back after 17 min on 2026-12-27, about 45 min on 2026-11-01; Invoice Ninja comes last, because it runs `chown -R` on the HDDs at each start):
- **The `backup-*-pod`s** are bare Pods and don't come back: `argocd app sync <app> --resource :Pod:<pod>` (filebrowser, immich, paperless). One that answers `Input/output error` lost its volume when Longhorn attached it again: delete it, then run the same command.
- **CoreDNS** moves to the VPS while `ns561436` is down. Both pods then stay there: delete one (`kubectl -n kube-system delete pod <pod>`) and it comes back on `ns561436`.
- **Plex** once came back hung (no HTTP, even inside its pod): `kubectl -n sushiflix delete pod -l app=plex`.

### Replace a failed disk

`ns561436` mirrors its two HDDs with mdadm (RAID 1): `md2` is `/boot`, `md3` is `/`. Each disk also has its own EFI partition (`sdX1`, mounted by its label `EFI_SYSPART`) and an unused swap partition (`sdX4`). SMART alerts come from `smartctl-exporter` (#183). OVH ticket: Incident > Serveur dédié > panne matériel > disque défectueux, with the serial of the disk to replace and a cold swap allowed. On 2026-11-07 OVH replaced `sda` (#182). After the reboot, as root:

```sh
lsblk -d -o NAME,SIZE,SERIAL,MODEL   # names can swap at boot: find the kept disk by its serial
cat /proc/mdstat; mdadm --detail /dev/md3   # which disk the arrays still run on ([_U])
wipefs -n /dev/sda; blockdev --getsize64 /dev/sda /dev/sdb   # the new disk: blank, at least as big
sgdisk --replicate=/dev/sda /dev/sdb && sgdisk -G /dev/sda && blockdev --rereadpt /dev/sda   # the kept disk's partition table, new GUIDs (no partprobe here)
dd if=/dev/sdb1 of=/dev/sda1 bs=1M conv=fsync   # the EFI partition
sysctl -w dev.raid.speed_limit_max=20000   # KB/s, while the apps come back
mdadm --manage /dev/md2 --add /dev/sda2
mdadm --manage /dev/md3 --add /dev/sda3
sysctl -w dev.raid.speed_limit_max=160000   # once IO pressure is down: above that the rebuild isn't faster, IO pressure keeps rising
watch cat /proc/mdstat
```

The rebuild of `md3` (8 TB) took 23.5 h at 75–135 MB/s, with about 5% IO pressure. The sysctl doesn't survive a reboot.

### Control Plane Node

Since 2026-09-27 the control plane runs on the VPS and `ns561436` is a plain worker. The nodes are set up by [`ansible/bootstrap.yaml`](./ansible/bootstrap.yaml), the cluster by [`kubeadm/cluster-config.yaml`](./kubeadm/cluster-config.yaml). Migration log: [README at `3cffd9d`](https://github.com/Androz2091/k8s-infrastructure/blob/3cffd9d/README.md#control-plane-node).

What the playbook doesn't do:

- each node's WireGuard key pair, generated once on the node (the public key goes in the inventory);
- restarting kube-proxy after `k8s_api_address` changes;
- starting the apps in small batches after a full restart (the HDDs saturate).


### Upgrade Kubernetes

One minor version per hop (kubeadm can't skip one), control plane first. Set the playbook's `vars:` to the next minor (CRI-O follows Kubernetes' minor; `pause_image` is the kubeadm minor's) and `kubernetesVersion` in `kubeadm/cluster-config.yaml`, then:

```sh
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yaml --tags repos --diff   # the apt repositories and their signing keys only (Kubernetes' key expires on 2029-02-22)
# VPS: kubeadm first, then the control plane (1-3 min without API). Cordoned meanwhile, so the CoreDNS
# that kubeadm re-applies stays on ns561436 (its pods can't reach the API from the VPS before #130)
kubectl cordon vps-ab240c42
sudo apt-mark unhold kubeadm && sudo apt-get update && sudo apt-get install -y kubeadm=$K && sudo apt-mark hold kubeadm
sudo kubeadm upgrade plan && sudo kubeadm upgrade apply v${K%-*} -y
# ns561436: kubeadm, then its kubelet config
sudo apt-mark unhold kubeadm && sudo apt-get update && sudo apt-get install -y kubeadm=$K && sudo apt-mark hold kubeadm && sudo kubeadm upgrade node
# each node, VPS first
sudo apt-mark unhold cri-o kubelet kubectl && sudo apt-get install -y -o Dpkg::Options::=--force-confold cri-o=$C kubelet=$K kubectl=$K && sudo apt-mark hold cri-o kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart crio kubelet
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yaml --diff                # converges the rest; a second run: changed=0
```

Restarting CRI-O and kubelet on the same version leaves the running containers alone (each container's `conmon` lives outside `crio.service`'s cgroup). **A new CRI-O minor restarts every container on the node:**
- installing the package restarts `crio` by itself (the old package's `postrm`), so `apt-get install` is already the switch
- the new minor removes the old pod sandboxes at start, and kubelet recreates them all

The containers get a normal stop (Postgres shut down cleanly on 2026-11-01), and the apps take 20 to 40 minutes to come back: every volume reattaches on the HDDs, Harbor comes back last, and the apps that pull from it wait in crash-loop backoff. So on `ns561436`, install CRI-O in a quiet hour. Then `kubectl uncordon vps-ab240c42`.

Before cordoning, take an etcd snapshot (`kubectl -n kube-system create job --from=cronjob/etcd-snapshot etcd-snapshot-before-<version>`): the job runs on the VPS, so it stays Pending while the VPS is cordoned. After each hop, the etcd-snapshot CronJob takes kubeadm's new etcd image, and the bare `backup-*-pod`s come back with `argocd app sync <app> --resource :Pod:<pod>`.

A patch release (1.37.3 → 1.37.4 on 2026-12-27) only changes kubeadm, kubelet and kubectl: leave CRI-O alone and no app restarts.

On 2026-12-03 (1.35 → 1.36 → 1.37, etcd 3.6 → 3.7), the worker's apps were back about 10 and 6 minutes after the CRI-O switch. Jellyfin 12 refuses to start with less than 2 GiB free in `/config/data` (#228), which only shows at a restart.

### Troubleshooting

#### Prometheus KubeClientCertificateExpiration

A client certificate used against the API server expires soon. kubeadm's own certificates last 1 year: check and renew them on the VPS, then restart the control plane pods so they load the new ones (the renewal restarts nothing, e.g. move their manifests out of `/etc/kubernetes/manifests` and back). kubelet renews its own certificate by itself; your admin certificate is renewed with `k8s-login`.

```sh
sudo kubeadm certs check-expiration
sudo kubeadm certs renew all
```

#### OpenSSL error

Some requests fail with `curl: (35) … tlsv1 alert internal error` (about 1 in 5, on any site): a certificate Caddy can't obtain or renew (a hostname whose DNS no longer points here), or two Caddy processes on the same ports ([serverfault](https://serverfault.com/questions/1167816/openssl-routinesssl3-read-bytestlsv1-alert-internal-error-with-kubernetes-and/1168625#1168625)).

#### fsnotify watcher error

`kubectl logs -f` failing with `failed to create fsnotify watcher: too many open files` means the node ran out of inotify instances (Debian allows 128 per user, shared by every container running as that user). The playbook raises the limits on every node (`--tags kernel`).
