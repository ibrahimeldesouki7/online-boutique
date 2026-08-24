# Online Boutique

Polyglot microservices demo of a cloud-native e-commerce store. This repository holds **application source** and a GitLab CI pipeline that tests, scans, builds, and triggers GitOps deployment.

Based on [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo).

## Architecture

Services communicate over **gRPC**. The **frontend** is the HTTP entry point for the shop UI.

| Service | Language | Role |
| --- | --- | --- |
| `frontend` | Go | Web UI and API gateway |
| `cartservice` | C# | Shopping cart (Redis-backed) |
| `productcatalogservice` | Go | Product catalog |
| `currencyservice` | Node.js | Currency conversion |
| `paymentservice` | Node.js | Payment processing |
| `shippingservice` | Go | Shipping quotes and tracking |
| `emailservice` | Python | Order confirmation emails |
| `checkoutservice` | Go | Checkout orchestration |
| `recommendationservice` | Python | Product recommendations |
| `adservice` | Java | Contextual ads |
| `loadgenerator` | Python | Synthetic traffic (Locust) |

## Repository layout

```
app-code/src/     Microservice source and Dockerfiles
.gitlab-ci.yml    CI/CD pipeline
```

Kubernetes manifests live in the companion GitOps project: [`itotti10/online-boutique-gitops`](https://gitlab.com/itotti10/online-boutique-gitops).

## Prerequisites

- Docker
- Language SDKs only if you build a service locally (Go 1.19+, Java 21, .NET, Node.js, Python 3)

## Build a service

Each service has a `Dockerfile` under `app-code/src/<service>/`.

```bash
docker build -t online-boutique/adservice:v0.8.0 app-code/src/adservice
```

Replace `adservice` with any service directory name.

## CI/CD (GitLab)

Pipeline defined in `.gitlab-ci.yml`:

| Stage | Purpose |
| --- | --- |
| `unit_test` | Unit tests |
| `security_scan` | SAST |
| `build_and_push` | Container image build and registry push |
| `deploy_pipeline` | Triggers `online-boutique-gitops` (`master`, `strategy: depend`) |

Pipeline variables: `MS_NAME` (default `gcr-adservice`), `MS_VERSION` (default `v0.8.0`).

## License

Application code retains the original Google LLC Apache 2.0 license headers.
