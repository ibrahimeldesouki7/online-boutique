# Online Boutique

Polyglot microservices demo of a cloud-native e-commerce store. This repository holds **application source** and a GitHub Actions workflow that builds and publishes a service image, then triggers the companion GitOps repository.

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
.github/workflows/build-and-dispatch.yml    GitHub Actions pipeline
```

Kubernetes manifests live in the companion GitOps project: [`itotti10/online-boutique-gitops`](https://github.com/ibrahimeldesouki7/online-boutique-gitops).

## Prerequisites

- Docker
- Language SDKs only if you build a service locally (Go 1.19+, Java 21, .NET, Node.js, Python 3)

## Build a service

Each service has a `Dockerfile` under `app-code/src/<service>/`.

```bash
docker build -t online-boutique/adservice:v0.8.0 app-code/src/adservice
```

Replace `adservice` with any service directory name.

## CI/CD (GitHub Actions)

Workflow defined in `.github/workflows/build-and-dispatch.yml`:

| Stage | Purpose |
| --- | --- |
| `legacy-placeholder-checks` | Preserves original echo-only unit-test placeholder; no test command was defined |
| `legacy-placeholder-checks` | Preserves original echo-only security placeholder; no SAST tool was defined |
| `build_and_push` | Container image build and registry push |
| `deploy_pipeline` | Triggers `online-boutique-gitops` (`master`, `strategy: depend`) |

Workflow configuration: repository secrets `AWS_ROLE_ARN` and `GITOPS_REPOSITORY_TOKEN`; repository variable `AWS_REGION`. See [GitHub Actions setup](docs/GITHUB_ACTIONS.md). Original pipeline variables: `MS_NAME` (default `gcr-adservice`), `MS_VERSION` (default `v0.8.0`).

## License

Application code retains the original Google LLC Apache 2.0 license headers.
