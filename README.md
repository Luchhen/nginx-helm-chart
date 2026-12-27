# nginx-helm-chart — GitOps lab on k3s

A small nginx web app delivered end to end on a two-node k3s cluster:

```
git push ─▶ GitHub Actions (self-hosted runner)
              ├─ docker build  app/
              ├─ docker push   ─▶ Harbor (private registry)
              └─ bump image tag in helm/nginx-app/values.yaml, push back to GitHub
                                   │
Argo CD watches the repo ◀─────────┘
   └─ syncs the Helm chart ─▶ k3s pulls the new image from Harbor ─▶ new pod

OpenTelemetry Collector (DaemonSet) ─▶ ingress logs, node + ingress metrics, traces ─▶ SigNoz
```

## Repository layout

| Path | What it is |
|---|---|
| `app/` | The site: `index.html`, `nginx.conf` (JSON access log, `/nginx_status`), `Dockerfile` (`nginx:alpine`) |
| `helm/nginx-app/` | Helm chart: Deployment, Service, Ingress, nginx ConfigMap, OpenTelemetry Collector (DaemonSet, ConfigMap, RBAC) |
| `helm/nginx-app/values.yaml` | Image repository and tag, pull secret, ingress, SigNoz endpoint |
| `.github/workflows/ci.yaml` | Build → push to Harbor → update the image tag |

## Lab setup

- Two VirtualBox VMs on a NAT network, ports forwarded so they are reachable from the host.
- k3s: one server node and one agent node.
- Harbor on the server VM, plain HTTP on port 8080.

Replace `<harbor-host>` below with your Harbor address (this lab uses `10.0.2.15:8080`, which is
also the repository set in `values.yaml`).

## 1. Harbor

1. Download the offline installer (v2.5.6) from the
   [Harbor releases page](https://github.com/goharbor/harbor/releases/tag/v2.5.6) and extract it:
   ```bash
   tar zxvf harbor-offline-installer-v2.5.6.tgz && cd harbor
   ```
2. Copy `harbor.yml.tmpl` to `harbor.yml` and set the hostname, port, and whether HTTPS is used.
   **Set your own `harbor_admin_password`** — do not keep the default.
3. Run `./install.sh`, then open Harbor in a browser and log in as `admin`.

Optional — **replication** between two Harbor instances: *Registries → New Endpoint* to register the
source Harbor, then *Replications → New Replication Rule*.

## 2. Let k3s pull from Harbor

Harbor runs on plain HTTP, so every node needs to know about it. Create
`/etc/rancher/k3s/registries.yaml` on **each** node:

```yaml
mirrors:
  "<harbor-host>":
    endpoint:
      - "http://<harbor-host>"
```

Then restart k3s (`sudo systemctl restart k3s` on the server, `k3s-agent` on the agent).

Create the pull secret the chart refers to (`imagePullSecrets: harbor-secret`). Read the password
from a prompt so it never lands in shell history:

```bash
read -rsp "Harbor password: " HARBOR_PW; echo
kubectl create secret docker-registry harbor-secret \
  --docker-server=<harbor-host> \
  --docker-username=<harbor-user> \
  --docker-password="$HARBOR_PW" \
  --namespace=default
unset HARBOR_PW
```

## 3. Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd          # wait until all are Running

# expose the UI on a NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
kubectl get svc argocd-server -n argocd

# initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

Create the application (*Applications → New App*):

| Field | Value |
|---|---|
| Application name | `nginx-app` |
| Project | `default` |
| Sync policy | Automatic |
| Repository URL | `https://github.com/Luchhen/nginx-helm-chart.git` |
| Path | `helm/nginx-app` |
| Cluster | `https://kubernetes.default.svc` |
| Namespace | `default` |
| Values file | `values.yaml` |

Check it:

```bash
kubectl get pods -n default
kubectl get svc,ingress -n default
```

## 4. CI with GitHub Actions

The workflow runs on a **self-hosted runner** inside the lab, because GitHub's hosted runners cannot
reach a private Harbor.

1. *Settings → Actions → Runners → New self-hosted runner*, follow the steps on the VM, then install
   it as a service:
   ```bash
   sudo ./svc.sh install
   sudo ./svc.sh start
   ```
2. Add the repository secrets used by `ci.yaml`: `HARBOR_URL`, `HARBOR_USERNAME`, `HARBOR_PASSWORD`.
   The workflow logs in with `--password-stdin`, so the password never appears in the job log.

On every push to `main`:

1. The runner builds the image and tags it with the commit SHA and `latest`.
2. It pushes both tags to Harbor.
3. It writes the new SHA into `values.yaml` and pushes that commit back to `main`.
4. Argo CD sees the change and rolls out the new pod.

The tag-bump commit is pushed with `GITHUB_TOKEN`, and GitHub does not start workflows from pushes
made with that token, so the pipeline does not loop.

**Try it:** edit `app/index.html`, commit and push, then watch the new pod roll out:

```bash
kubectl get pods -n default -w
```

## 5. Monitoring — OpenTelemetry → SigNoz

The chart deploys an OpenTelemetry Collector as a DaemonSet (`otel/opentelemetry-collector-contrib`)
that sends to SigNoz over OTLP:

| Signal | Source |
|---|---|
| Logs | ingress-nginx controller pod logs (`filelog` receiver) |
| Metrics | node CPU, memory, disk, network, load, filesystem (`hostmetrics`) and the ingress controller's Prometheus endpoint |
| Traces | OTLP on ports 4317 (gRPC) and 4318 (HTTP), for traces from the ingress controller |

All signals are tagged `service.name=nginx-argocd-app`. The SigNoz endpoint is set in
`values.yaml` (`signoz.endpoint`) and in `templates/otel-configmap.yaml`; change both to your own
SigNoz address.
