# Repository Guidelines

## Project Structure & Module Organization

Reusable OCI Terraform modules live under `modules/oci/`: `compute/instance`,
`networking/vcn`, and `security/nsg`. Environment-specific roots are under
`envs/production/oci/uk-london-1/`. Apply `_platform` (VCN, subnets, NSGs)
before `app` (Kubernetes compute instances); `app` reads the sibling
`_platform/terraform.tfstate` through local remote state. Cloud-init for nodes
lives at `app/templates/k8s-node-init.sh.tftpl`.

Keep modules environment-agnostic. When adding an environment or region,
preserve the `_platform` + `app` sibling layout and update matching variable
types in both a module and its environment passthrough.

## Build, Test, and Development Commands

Run Terraform commands from the environment root you changed, for example:

```sh
cd envs/production/oci/uk-london-1/_platform
terraform init
terraform validate
terraform plan
```

Run `terraform fmt -recursive` before submitting changes. Authenticate before
plans or applies that access OCI: `oci session authenticate --region uk-london-1`.
Apply `_platform` before `app`; destroy in the reverse order. There is no CI,
Makefile, linter, or automated test suite in this repository.

## Coding Style & Naming Conventions

Use idiomatic HCL with two-space alignment, lowercase `snake_case` variable
and output names, and meaningful `for_each` map keys. Keep resource names
short and descriptive (for example, `oci_core_vcn.main`). Prefer extending the
existing module interfaces over embedding provider resources in environment
roots.

The cloud-init file is a Terraform template: escape literal shell
interpolations as `$${variable}`; `${variable}` is evaluated by `templatefile()`.

## Testing Guidelines

Formatting, `terraform validate`, and a scoped `terraform plan` are the
required checks. Review plan output for accidental replacement or deletion,
especially for network resources and cluster nodes. Never paste state or
`terraform.tfvars` contents into logs, commits, or pull requests.

## Commit & Pull Request Guidelines

Use concise imperative commit subjects, such as `Add NSG rule for API access`.
For nontrivial infrastructure changes, include a focused body explaining the
intent and validation performed. Pull requests should describe affected layer(s),
link the related issue when available, and include the relevant validation or
plan result. Add screenshots only when documentation or visual output changes.

## Security & Configuration

`*.tfvars`, `*.tfstate*`, `.terraform/`, and provider lock files are ignored.
Treat tfvars and state as sensitive because they contain OCIDs, IP addresses,
and SSH-related configuration. Re-check OCI Always Free limits and image
architecture compatibility before resizing or changing cluster instances.
