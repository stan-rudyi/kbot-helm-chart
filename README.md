# kbot Helm chart

Helm chart for deploying **kbot**, a Telegram bot, to a Kubernetes cluster.

The chart installs:

- a `Deployment` running the kbot container;
- a `Secret` with the Telegram token, exposed to the container as the `TELE_TOKEN` environment variable.

kbot is a long-polling bot, not an HTTP server, so the chart has no Service, Ingress or probes.

## Prerequisites

- Kubernetes cluster and `kubectl` configured to access it
- [Helm](https://helm.sh/docs/intro/install/) 3.x
- Telegram bot token from [@BotFather](https://t.me/BotFather)
- A published, pullable container image (default: `ghcr.io/stan-rudyi/kbot:v1.0.0-amd64`)

## Install

Install directly from the GitHub release package:

```bash
helm install kbot \
  https://github.com/stan-rudyi/kbot-helm-chart/releases/download/v1.0.0/kbot-0.1.0.tgz \
  --set secret.token=<YOUR_TELE_TOKEN>
```

Or download the package first:

```bash
curl -LO https://github.com/stan-rudyi/kbot-helm-chart/releases/download/v1.0.0/kbot-0.1.0.tgz
helm install kbot ./kbot-0.1.0.tgz --set secret.token=<YOUR_TELE_TOKEN>
```

> `secret.token` is required. The install fails without it.

### Verify

```bash
helm list
kubectl get pods
kubectl logs deploy/kbot
```

The pod should be in `Running` status. Then send a message to your bot in Telegram.

### Upgrade and uninstall

```bash
helm upgrade kbot ./kbot-0.1.0.tgz --set secret.token=<YOUR_TELE_TOKEN>
helm uninstall kbot
```

## Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of pod replicas | `1` |
| `image.repository` | Image registry and owner | `ghcr.io/stan-rudyi` |
| `image.tag` | Image tag | `v1.0.0` |
| `image.arch` | Architecture suffix of the tag (`amd64`, `arm64`) | `amd64` |
| `secret.name` | Name of the Kubernetes Secret | `kbot` |
| `secret.env` | Environment variable name inside the container | `TELE_TOKEN` |
| `secret.key` | Key inside the Secret | `token` |
| `secret.token` | Telegram bot token (**required**) | `""` |

The final image reference is built as:

```
<image.repository>/<chart name>:<image.tag>-<image.arch>
```

With defaults: `ghcr.io/stan-rudyi/kbot:v1.0.0-amd64`.

### Examples

Run on an ARM node (for example Apple Silicon):

```bash
helm install kbot ./kbot-0.1.0.tgz \
  --set secret.token=<YOUR_TELE_TOKEN> \
  --set image.arch=arm64
```

Use a different image tag:

```bash
helm install kbot ./kbot-0.1.0.tgz \
  --set secret.token=<YOUR_TELE_TOKEN> \
  --set image.tag=v1.1.0
```

## Troubleshooting

| Symptom | Likely cause and fix |
|---------|----------------------|
| `Error: ... secret.token is required` | Pass `--set secret.token=<YOUR_TELE_TOKEN>` |
| `ImagePullBackOff` | The image or tag does not exist, or the package is private. Check `kubectl describe pod` and make sure the image is public |
| `exec format error` in pod logs | Image architecture does not match the node. Set `--set image.arch=arm64` or `amd64` accordingly |
| Pod restarts with an auth error in logs | Wrong or revoked Telegram token. Create a new one in BotFather and run `helm upgrade` |

## Development

Lint and render the chart locally:

```bash
helm lint kbot --set secret.token=test
helm template kbot ./kbot --set secret.token=test
```

Package the chart:

```bash
helm package kbot
```

Create a release and attach the package:

```bash
gh release create v1.0.0 --title "v1.0.0" --notes-file RELEASE_NOTES.md
gh release upload v1.0.0 kbot-0.1.0.tgz
gh release list
```

Do not commit `*.tgz` files or real tokens to the repository.

## Repository structure

```
.
├── kbot/                  # Helm chart
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── deployment.yaml
│       ├── secret.yaml
│       └── NOTES.txt
├── RELEASE_NOTES.md       # release announcement
├── README.md
└── .gitignore
```
