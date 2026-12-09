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

| Variable | Purpose |
| --- | --- |
| `DOMAIN_NAME` | Public hostname for the application |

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

The chart enables a Traefik Ingress for the hostname configured with the `DOMAIN_NAME` repository variable:

- Application domain: `http://<DOMAIN_NAME>`

To test without a custom domain, set `DOMAIN_NAME` to `<your-public-ip>.nip.io`.

Create an A record with your DNS provider, pointing the hostname used by `DOMAIN_NAME` to your server's public IPv4 address:

| Type | Name | Value |
| --- | --- | --- |
| A | `example.com` | `<your-public-ip>` |

Allow inbound TCP traffic on port **80** in the server firewall and any cloud/network firewall. [nip.io](https://nip.io) resolves an IP-based hostname to the matching IP, so it can be used without creating a separate DNS record.

To confirm the Ingress was created:

```sh
kubectl get ingress --namespace default
kubectl get pods --namespace kube-system -l app.kubernetes.io/name=traefik
```

The current chart is configured for HTTP only. HTTPS requires TLS configuration, such as cert-manager or a configured Traefik certificate resolver, and is not enabled by this workflow.

## Validate the Helm chart locally

```sh
helm lint ./helm
helm template app ./helm
```
