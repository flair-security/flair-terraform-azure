# flair-terraform-azure

flair-terraform-azure provides Terraform modules to provision FLAIR on Azure — AKS, Azure Database for PostgreSQL, Azure Cache for Redis, ACR and workload identity — as pure infrastructure, with no application logic. See the [FLAIR org overview](https://github.com/flair-security/.github) for how it fits with the rest of the ecosystem.

**Status:** pre-MVP scaffolding — no modules committed yet. Listed as "future" in the org roadmap, sequenced after the core MVP is solid.

## Stack

- Terraform 1.10+
- AzureRM provider >= 4.0

## Getting started

```bash
# Init
terraform init

# Validate
terraform validate

# Format check
terraform fmt -check -recursive

# Plan (requires Azure credentials)
az login
terraform plan -var-file=envs/dev.tfvars

# Security scan
tflint --recursive
tfsec .
checkov -d .

# Docs
terraform-docs markdown . > README.md
```

`terraform apply` and `terraform destroy` are intentionally left out — this repo's CLAUDE.md forbids running them outside CI/CD (a human approval step is required).

## Documentation

Docs live in [flair-docs](https://github.com/flair-security/flair-docs) — the docs site itself is still under construction.

## Contributing

See the org-wide [CONTRIBUTING.md](https://github.com/flair-security/.github/blob/main/CONTRIBUTING.md).

## Security

See the org-wide [SECURITY.md](https://github.com/flair-security/.github/blob/main/SECURITY.md) for how to report vulnerabilities.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
