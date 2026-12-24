# Phase 24 — Terraform, Kubernetes and Helm

**Duration:** 6 evenings · **Week 30–31** · **9 steps** · **Learning only**

Two separate lessons. **Terraform** fixes a real problem: the Phase 22 server was built by hand, and nobody could rebuild it exactly. **Kubernetes** solves no problem this app has. You learn it because most backend jobs use it, on a throwaway machine, and then you delete it (ADR 0004, NFR-6). Production stays on Compose.

**Done when:** `terraform apply` builds a fresh server that serves your app after you restore last night's backup onto it, a Helm release on k3s survives a broken deploy with one `helm rollback`, and the lab is destroyed with the provider console showing nothing left of it.

**Implements:** NFR-6, ADR 0004 (Terraform, Kubernetes k3s, Helm — learning only)

**Tools introduced:** Terraform, the Hetzner Cloud provider, cloud-init, k3s, kubectl, Traefik Ingress, Helm

---

## 24.1 Write the server as code

**Why:** If the VPS dies tonight, you would rebuild it from memory and the Phase 22 notes, and you would get something slightly wrong.

**Learn this:**

- **Imperative** setup is a list of commands: "create a server, then open port 443". **Declarative** setup describes the end state: "a server exists with ports 22, 80, 443 open". **Terraform** is declarative. It compares your files with what exists and makes only the changes needed.
- A **provider** is the plugin that talks to one cloud's API. This uses Hetzner (`hcloud`); DigitalOcean's provider works the same way. A **resource** is one thing the provider manages: a server, a firewall, an SSH key.
- **cloud-init** runs a script on the server's first boot: step 22.1 written down, so the server locks itself down before you log in. The cloud firewall sits **outside** the VM, so the Docker trap (22.1) cannot open a hole in it.

**File:** `infra/terraform/main.tf`

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    hcloud = { source = "hetznercloud/hcloud", version = "~> 1.71" }
  }
}

provider "hcloud" {} # reads HCLOUD_TOKEN from the environment; the token never goes in a file

variable "location" { default = "sin" }      # Singapore (unverified — check: hcloud location list)
variable "server_type" { default = "cpx11" } # x86 (unverified — check: hcloud server-type list)
variable "k8s_lab" {
  type    = bool
  default = false
}

locals {
  ssh_key = trimspace(file(pathexpand("~/.ssh/id_ed25519.pub")))
}

resource "hcloud_ssh_key" "admin" {
  name       = "ledger-admin"
  public_key = local.ssh_key
}

resource "hcloud_firewall" "web" {
  name = "ledger-web"
  dynamic "rule" {
    for_each = ["22", "80", "443"]
    content {
      direction  = "in"
      protocol   = "tcp"
      port       = rule.value
      source_ips = ["0.0.0.0/0", "::/0"]
    }
  }
}

resource "hcloud_server" "ledger" {
  name         = "ledger-tf"
  image        = "ubuntu-26.04"
  server_type  = var.server_type
  location     = var.location
  ssh_keys     = [hcloud_ssh_key.admin.id]
  firewall_ids = [hcloud_firewall.web.id]
  user_data    = templatefile("${path.module}/cloud-init.yaml", { ssh_key = local.ssh_key })
}

output "ledger_ip" { value = hcloud_server.ledger.ipv4_address }
```

**File:** `infra/terraform/cloud-init.yaml`

```yaml
#cloud-config
# Step 22.1 as code. Never put a secret here: Terraform stores this file in its state.
users:
  - name: you
    groups: [sudo]
    shell: /bin/bash
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    ssh_authorized_keys: ["${ssh_key}"]
  - { name: deploy, shell: /bin/bash }
package_update: true
packages: [nginx, certbot, python3-certbot-nginx, ufw, unattended-upgrades, age, rclone]
write_files:
  - path: /etc/ssh/sshd_config.d/10-hardening.conf
    content: |
      PermitRootLogin no
      PasswordAuthentication no
      KbdInteractiveAuthentication no
      AllowUsers you deploy
runcmd:
  - ufw default deny incoming && ufw allow OpenSSH && ufw allow 80,443/tcp && ufw --force enable
  - curl -fsSL https://get.docker.com | sh && usermod -aG docker deploy
  - mkdir -p /opt/ledger /var/www/ledger/releases && chown -R deploy:deploy /opt/ledger /var/www/ledger
  - systemctl restart ssh
```

```bash
cd infra/terraform && export HCLOUD_TOKEN=...   # from the Hetzner console; never committed
terraform init               # downloads the provider, writes .terraform.lock.hcl (commit that)
terraform fmt && terraform validate
```

**Check it works:** `terraform validate` prints `Success! The configuration is valid.`

**Read:** https://developer.hashicorp.com/terraform/intro

---

## 24.2 Guard the state, review the plan, rebuild from nothing

**Why:** A backup proves the data survives. This proves the **server** survives too: from zero to a working app, using only code and backups.

**Learn this:**

- **State** (`terraform.tfstate`) maps each resource in your code to a real object in the cloud: it is how Terraform knows `hcloud_server.ledger` is server 12345678. **Lose it**, and Terraform forgets everything: the servers keep billing and the next `apply` makes duplicates. **Leak it**, and every attribute is readable in plain JSON, `user_data` included — so no secrets in resources. **Two people applying at once** can corrupt it, so teams use a **remote backend** with **locking** (an S3-compatible bucket, or HCP Terraform). Alone, local state is fine.
- `terraform plan` is a **review** of what `apply` would do: `+` create, `~` change in place, `-` destroy, `-/+` destroy and recreate. Read every `-/+` twice: replacing a server deletes its disk. A change to `user_data`, for example, usually forces it (unverified — your plan says so).
- **RTO** (recovery time objective) is how long a rebuild takes. You measure it here instead of guessing.

**Decision:** local state. `infra/terraform/.gitignore` lists `.terraform/`, `*.tfstate`, `*.tfstate.*` and `*.tfvars`. After every `apply`, encrypt the state with the 22.4 age key and keep it next to the backups.

```bash
terraform plan -out tfplan     # read it; expect "3 to add, 0 to change, 0 to destroy"
terraform apply tfplan         # note the time
ssh you@$(terraform output -raw ledger_ip) cloud-init status --wait
# then, from your notes and password manager: copy compose.yml, .env, api.env and
# deploy.sh into /opt/ledger, restore last night's dump (22.4), run deploy.sh <sha>,
# point the "vps" DNS record at the new IP and get its certificate (22.5)
```

**Check it works:** The new server shows your real balances and the ledger sum is `0`. `git status` shows no `.tfstate`. Write the minutes it took in `RUNBOOK.md` as your RTO. Then decide: production stays on the hand-built server, or moves here

**Read:** https://developer.hashicorp.com/terraform/language/state

---

## 24.3 Start a throwaway single-node k3s cluster

**Why:** You want to see Kubernetes run your own app, not a tutorial's, at the price of one small server for a few evenings.

**Learn this:**

- **Kubernetes** (k8s) runs containers across machines and keeps them in the state you describe. A **cluster** is the whole system. A **node** is one machine in it. The **control plane** stores the desired state and keeps fixing the difference. `kubectl` is the command line.
- **k3s** is a small, complete Kubernetes in one binary. It ships the **Traefik** Ingress controller (24.5). One node means no high availability: if the VM dies, the cluster dies. That is fine for learning, and it is one honest reason this app does not need Kubernetes.

**File:** `infra/terraform/main.tf` — add `resource "hcloud_server" "k8s_lab"`: a copy of `ledger` with `count = var.k8s_lab ? 1 : 0`, `name = "ledger-k8s-lab"`, `server_type = "cpx21"` (k3s wants about 2 GB of memory) and `user_data` from `cloud-init-k3s.yaml`. That file starts with the same `users` block as 24.1, then:

```yaml
# cloud-init-k3s.yaml, after the users block. No ufw: it fights k3s's own network rules.
packages: [postgresql]
runcmd:
  - curl -sfL https://get.k3s.io | sh -
  - curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash   # unverified — check current docs
```

```bash
terraform apply -var k8s_lab=true
ssh you@<lab-ip>
mkdir -p ~/.kube && sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/config && chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config && kubectl get nodes -o wide
```

**Check it works:** One node shows `Ready`. `kubectl get pods -A` shows `traefik` and `coredns` running

**Read:** https://docs.k3s.io/quick-start

---

## 24.4 Keep Postgres outside the cluster

**Why:** The ledger's database is the one thing you cannot rebuild. Kubernetes is built for things you can.

**Learn this:** A **stateless** container can be killed and replaced anywhere, and Kubernetes does that freely: it moves Pods, restarts them, replaces nodes. A database is **stateful**: its disk must follow it, and only one copy may write. Doing that in Kubernetes needs persistent volumes, StatefulSets, and usually an operator for backups and failover. Each is a new way to lose data. Teams that run Kubernetes very often keep Postgres on a managed service or its own machine. Here Postgres runs on the VM itself, outside k3s, with fake data.

```bash
sudo -u postgres psql -c "create user ledger password 'lab-only'" -c "create database ledger owner ledger"
echo "listen_addresses = '*'" | sudo tee /etc/postgresql/*/main/conf.d/lab.conf
echo "host ledger ledger 10.42.0.0/16 scram-sha-256" | sudo tee -a /etc/postgresql/*/main/pg_hba.conf
sudo systemctl restart postgresql                # 10.42.0.0/16 is where k3s gives Pods their IPs
pg_restore --no-owner -d postgres://ledger:lab-only@localhost/ledger b1-seed.dump   # scp'd over: B1's fake data, never real

kubectl create namespace ledger && kubectl config set-context --current --namespace ledger
kubectl create secret generic ledger-api-secrets \
  --from-literal=DATABASE_URL=postgres://ledger:lab-only@<node-internal-ip>:5432/ledger \
  --from-literal=JWT_SECRET="$(openssl rand -base64 32)"
```

A **Secret** is only base64-encoded, not encrypted. Anyone who can read Secrets in the namespace can read the values. That is why you create it by hand and never commit it.

No `REDIS_URL`: it is optional (23.4), so each Pod keeps its own rate-limit counters. Fine for a lab.

**Check it works:** `kubectl get secret ledger-api-secrets` exists, and `psql` on the VM shows B1's transactions

**Read:** https://kubernetes.io/docs/concepts/configuration/secret/

---

## 24.5 Translate Compose into Kubernetes objects

**Why:** You already describe the app in `compose.yml`. Most of it maps one to one, and the parts that do not are the lesson.

**Learn this:**

| Compose | Kubernetes |
| --- | --- |
| a service's container | a **Pod** (one or more containers scheduled together) |
| `restart`, two copies (`api1`, `api2`) | a **Deployment**: "keep 2 Pods of this image running" |
| `environment` / `api.env` | a **ConfigMap** (plain settings) and a **Secret** |
| `healthcheck` | **probes** |
| `depends_on: migrate` | nothing: a Helm hook Job, run before the rollout (24.6) |

**Probes** are how Kubernetes asks a Pod how it is. A failing **liveness** probe restarts the container, so it points at `/health`, which has no dependencies (14.4). A failing **readiness** probe only takes the Pod out of traffic, so it points at `/ready`, which checks the database. Swap them, and one Postgres hiccup restarts every Pod in a loop.

A **Service** is a stable name and IP in front of every Pod with a matching label; only ready Pods get traffic. It is the load balancer of 23.2, built in. An **Ingress** routes a hostname or path to a Service, and the **Ingress controller** (Traefik in k3s) does the work, like Nginx in 22.6. `sslip.io` is a free DNS service: `api.203.0.113.10.sslip.io` resolves to `203.0.113.10`, so a lab needs no DNS record.

**File:** `infra/k8s/api.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: ledger-api }
data: { NODE_ENV: production, PORT: "4000", WEB_ORIGIN: https://app.yourdomain.com }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: ledger-api }
spec:
  replicas: 2
  selector: { matchLabels: { app: ledger-api } }
  strategy: { type: RollingUpdate, rollingUpdate: { maxSurge: 1, maxUnavailable: 0 } }
  template:
    metadata: { labels: { app: ledger-api } }
    spec:
      securityContext: { runAsNonRoot: true, runAsUser: 1000 } # the image's "node" user (11.1)
      containers:
        - name: api
          image: ghcr.io/you/ledger-api:<full sha>
          ports: [{ containerPort: 4000 }]
          envFrom: [{ configMapRef: { name: ledger-api } }, { secretRef: { name: ledger-api-secrets } }]
          livenessProbe: { httpGet: { path: /health, port: 4000 }, periodSeconds: 10, failureThreshold: 3 }
          readinessProbe: { httpGet: { path: /ready, port: 4000 }, periodSeconds: 5 }
          resources: { requests: { cpu: 100m, memory: 128Mi }, limits: { memory: 256Mi } }
          lifecycle: { preStop: { exec: { command: ["sleep", "5"] } } } # see 24.7
---
apiVersion: v1
kind: Service
metadata: { name: ledger-api }
spec: { selector: { app: ledger-api }, ports: [{ port: 80, targetPort: 4000 }] }
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: ledger-api }
spec:
  ingressClassName: traefik
  rules:
    - host: api.<lab-ip>.sslip.io
      http:
        paths: [{ path: /, pathType: Prefix, backend: { service: { name: ledger-api, port: { number: 80 } } } }]
```

If your GHCR package is private, create a pull secret with `kubectl create secret docker-registry ghcr ...` and add `imagePullSecrets: [{ name: ghcr }]` to the Pod spec. The B1 dump already holds the schema; from 24.6 on, a Helm hook runs migrations.

**Check it works:** `kubectl apply -f infra/k8s/api.yaml`: two `ledger-api` Pods show `1/1 Ready`, and from your laptop `curl http://api.<lab-ip>.sslip.io/ready` returns `ready`. `kubectl delete pod <one>`: curl keeps working while a new Pod replaces it. Stop Postgres: both Pods turn `0/1` but do **not** restart

**Read:** https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/

---

## 24.6 Package it as a Helm chart with values per environment

**Why:** Plain YAML repeats itself across environments and has no idea of a "release" you can roll back. Helm adds both.

**Learn this:**

- **Helm** is a package manager for Kubernetes. A **chart** is a folder of YAML **templates** with gaps. **Values** fill the gaps: `values.yaml` holds defaults, and one small file per environment overrides them. Each `helm upgrade` makes a numbered **release revision**, which is what `helm rollback` returns to.
- A **hook** runs a template at a set moment. A `pre-upgrade` Job runs migrations before any new Pod starts — the same rule as 11.5 and 23.6.

Move `api.yaml` into `infra/helm/ledger-api/templates/` (one file per kind), and replace the fixed parts with values.

**File:** `infra/helm/ledger-api/values.yaml`, `values-lab.yaml`, `values-prod.yaml`

```yaml
# values.yaml — defaults
replicas: 2
image: { repository: ghcr.io/you/ledger-api, tag: "" } # always --set image.tag=<git sha>
existingSecret: ledger-api-secrets # made with kubectl, never in git
config: { NODE_ENV: production, PORT: "4000", WEB_ORIGIN: https://app.yourdomain.com }
probes: { livenessPath: /health, readinessPath: /ready }
ingress: { host: api.example.com }
resources: { requests: { cpu: 100m, memory: 128Mi }, limits: { memory: 256Mi } }

# values-lab.yaml
ingress: { host: api.<lab-ip>.sslip.io }

# values-prod.yaml — what production WOULD look like. Not deployed (ADR 0004).
replicas: 3
ingress: { host: api.yourdomain.com }
```

**File:** `infra/helm/ledger-api/templates/deployment.yaml` (the changed lines)

```yaml
  replicas: {{ .Values.replicas }}
      annotations: # a config change must restart the Pods, or they keep the old values
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
        - image: "{{ .Values.image.repository }}:{{ required "set image.tag" .Values.image.tag }}"
          readinessProbe: { httpGet: { path: {{ .Values.probes.readinessPath }}, port: 4000 } }
```

**File:** `infra/helm/ledger-api/templates/migrate-job.yaml` — a `batch/v1` Job with `restartPolicy: Never`, the same image, `command: ["node", "dist/db/migrate-cli.js"]` (`migrate.js` only defines the function, step 4.4), the Secret in `envFrom`, and `NODE_ENV` and `WEB_ORIGIN` from `.Values.config` written into `env:` directly. Hooks run before the chart's ConfigMap exists, and `config.ts` refuses to start without `WEB_ORIGIN`. Add these annotations:

```yaml
"helm.sh/hook": pre-install,pre-upgrade
"helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

```bash
kubectl delete -f infra/k8s/api.yaml          # Helm takes over from here
helm lint infra/helm/ledger-api --set image.tag=$SHA
helm template ledger-api infra/helm/ledger-api -f infra/helm/ledger-api/values-prod.yaml --set image.tag=$SHA | less
helm upgrade --install ledger-api infra/helm/ledger-api -f infra/helm/ledger-api/values-lab.yaml --set image.tag=$SHA
```

**Check it works:** `helm lint` passes for both value files. `helm template` with `values-prod.yaml` shows `replicas: 3`. `helm list` shows revision 1 `deployed`

**Read:** https://helm.sh/docs/chart_template_guide/values_files/

---

## 24.7 Roll out, break it, roll back

**Why:** This is what Kubernetes is genuinely good at. See it work, and see where it can fool you.

**Learn this:** With `maxUnavailable: 0`, Kubernetes starts one new Pod, waits for it to pass **readiness**, then stops one old Pod, and repeats. A new Pod that never gets ready stalls the rollout, and the old Pods keep serving. But `helm upgrade` returns "deployed" as soon as it has sent the YAML. Always watch the rollout itself. The `preStop` sleep from 24.5 closes a classic race: a Pod gets SIGTERM at the same moment Traefik learns to stop sending it traffic. Five seconds of waiting lets Traefik catch up before the app stops accepting connections. Remove it once and watch the loop print a few `502`s.

```bash
while true; do curl -s -o /dev/null -w "%{http_code} " http://api.<lab-ip>.sslip.io/health; sleep 0.2; done
# second terminal — a good rollout:
helm upgrade ledger-api infra/helm/ledger-api -f infra/helm/ledger-api/values-lab.yaml --set image.tag=$NEWER_SHA
kubectl rollout status deploy/ledger-api
# a broken one: the new Pods can never become ready
helm upgrade ledger-api infra/helm/ledger-api -f infra/helm/ledger-api/values-lab.yaml \
  --set image.tag=$NEWER_SHA --set probes.readinessPath=/nope
kubectl rollout status deploy/ledger-api --timeout=90s   # fails
helm history ledger-api
helm rollback ledger-api                                 # back to the previous revision
```

`helm rollback` restores Kubernetes objects, never the database. A migration that already ran stays. The rule from 12.9 is the same here: only ship migrations you can leave in place.

**Check it works:** The curl loop prints only `200` through both upgrades and the rollback. `helm history` shows the failed revision and the rollback as a new revision

**Read:** https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment

---

## 24.8 Destroy the lab

**Why:** NFR-6. A forgotten cluster bills every hour, whether you look at it or not.

**Learn this:** `destroy` is `plan` in reverse, and the same review rule applies: read what it will delete. If production now runs on `ledger-tf` (24.2), do **not** run `destroy` — it would delete production too. Remove only the lab by turning its switch off. Some things outlive servers and keep billing: snapshots, volumes, spare IPs. Check the console, not just Terraform.

```bash
# production stayed on the hand-built server: remove everything Terraform made
terraform plan -destroy && terraform destroy
# production moved to ledger-tf: remove only the lab
terraform apply -var k8s_lab=false        # the plan must say "0 to add, 0 to change, 1 to destroy"
```

**Check it works:** The Hetzner console lists no lab server, volume, snapshot or IP, and the next invoice shows only cents for the lab

**Read:** https://developer.hashicorp.com/terraform/cli/commands/destroy

---

## 24.9 Keep Terraform; write down when Kubernetes is worth it

**Why:** The judgement is the lesson, not the YAML. Write it while the costs are fresh.

**Learn this:** Kubernetes earns its cost when **several** of these are true at once: many services owned by different teams, deploying on their own schedules; several machines, so a node can die and the work moves (single-node k3s gave you none of that); load that swings enough to need automatic scaling; and a platform team that owns the cluster, its upgrades and its security.

What it cost you this phase: a control plane using memory on a small VM, a second way to describe the same app, more ways for a deploy to fail, and a cluster that needs patching like any server. For one user, one API and one database, Compose on one VPS (Phases 22–23) does everything you need. Terraform is different. It made the server rebuildable, and it costs nothing when you are not using it. Keep it.

**File:** `docs/adr/0007-back-to-compose.md` — status Accepted: production stays on Compose; Terraform stays for the server; the Helm chart stays in the repo as a record, not deployed. "Revisit when" names the conditions above.

**Check it works:** Production still runs on Compose. `infra/terraform` can rebuild it. The ADR says what would make you choose Kubernetes for real
