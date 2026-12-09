# K3s Deploy Lab

A small PHP application deployed to a K3s cluster with Docker, Helm, and GitHub Actions. Nginx serves the application and forwards PHP requests to PHP-FPM running alongside it in the same Kubernetes pod.

## Architecture

- `public/` contains the PHP application.
- `docker/php/Dockerfile` builds the PHP-FPM image.
- `docker/nginx/Dockerfile` builds the Nginx image and copies its configuration.
- `helm/` contains the Kubernetes chart for both containers and the Ingress.
- `.github/workflows/github.yml` builds and pushes both images, then deploys the chart.

## Prerequisites

- Docker
- Helm CLI for local chart validation (the workflow installs the latest Helm)
- A running K3s cluster with Traefik enabled
- A Docker Hub repository at `abdelalitouil/sandbox`
- A DNS name and a public IP address for the K3s server

## Deploy with GitHub Actions

The workflow runs on pushes to `main` and can also be started manually from the **Actions** tab. It builds and pushes these images:

```text
abdelalitouil/sandbox:php-<commit-sha>
abdelalitouil/sandbox:nginx-<commit-sha>
```

It then deploys Helm release `app` to the `default` namespace, using the images built for that commit.

Add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
| --- | --- |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token (recommended) |
| `KUBECONFIG` | Kubeconfig contents for the target K3s cluster |

Add these repository variables under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Example | Purpose |
| --- | --- | --- |
| `DOMAIN_NAME` | `apptest.business-gestion.com` | Public hostname for the application |

The GitHub-hosted runner must be able to reach the Kubernetes API endpoint in the kubeconfig. Restrict access to the API server; if it is private, use a self-hosted runner or an approved private connection.

The Helm chart references an image pull secret named `dockerhub`. If the Docker Hub repository is private, create that secret in the `default` namespace before deploying:

```sh
kubectl create secret docker-registry dockerhub \
  --namespace default \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username='<docker-hub-username>' \
  --docker-password='<docker-hub-access-token>'
```

If the repository is public, you can instead remove `imagePullSecrets` from `helm/values.yaml`.

## DNS and application URLs

The chart enables a Traefik Ingress for both the configured domain and an IP-based test hostname:

- Application domain: `http://<DOMAIN_NAME>`

Create an A record with your DNS provider, pointing the hostname used by `DOMAIN_NAME` to your server's public IPv4 address. For example, for `apptest.business-gestion.com`:

| Type | Name | Value |
| --- | --- | --- |
| A | `apptest` | `<your-public-ip>` |

Allow inbound TCP traffic on port **80** in the server firewall and any cloud/network firewall. The test hostname uses [nip.io](https://nip.io) to resolve the IP to a hostname, so it can be used without creating a separate DNS record.

To confirm the Ingress was created:

```sh
kubectl get ingress --namespace default
kubectl get pods --namespace kube-system -l app.kubernetes.io/name=traefik
```

The current chart is configured for HTTP only. HTTPS requires TLS configuration, such as cert-manager or a configured Traefik certificate resolver, and is not enabled by this workflow.

## Build images locally

Run these commands from the repository root:

```sh
docker build --file docker/php/Dockerfile --tag k3s-deploy-lab/php:local .
docker build --file docker/nginx/Dockerfile --tag k3s-deploy-lab/nginx:local .
```

## Validate the Helm chart locally

```sh
helm lint ./helm
helm template app ./helm
```
