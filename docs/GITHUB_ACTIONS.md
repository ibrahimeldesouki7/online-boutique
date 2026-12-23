# GitHub Actions configuration

Workflow: [build-and-dispatch.yml](../.github/workflows/build-and-dispatch.yml)

## Required configuration

Repository secrets:
- `AWS_ROLE_ARN`: IAM role assumed with GitHub OIDC; grant only the ECR permissions required by this pipeline.
- `GITOPS_REPOSITORY_TOKEN`: fine-grained token with Actions: write permission on `online-boutique-gitops` to dispatch the downstream workflow.

Repository variables:
- `AWS_REGION`: AWS region containing the ECR repository.
- `ONLINE_BOUTIQUE_ECR_REPOSITORY`: optional override for the ECR repository name; by default the workflow uses `gcr-<service>` (for example, `gcr-adservice`).

The current GitLab unit-test and SAST jobs only echoed status messages. The workflow preserves those placeholders and does not claim they execute real tests or scans. The build currently defaults to the `adservice` Dockerfile. Use workflow_dispatch to select another service directory; ensure the target ECR repository and GitOps image alias are configured consistently before doing so.

Configure the IAM role trust policy for GitHub's OIDC provider and restrict the subject to this repository and intended branch. No long-lived AWS access keys are needed.
