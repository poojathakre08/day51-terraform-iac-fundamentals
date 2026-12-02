# DevOps Winter Arc — Day 51: Terraform Infrastructure as Code Fundamentals

[![Terraform](https://shields.io)](https://hashicorp.com)
[![Provider](https://shields.io)](https://terraform.io)
[![Cost](https://shields.io)](#cleanup--cost-safety)

A hands-on introduction to **Terraform's core workflow** using the `hashicorp/local` provider to provision, update, inspect, and safely destroy a local file resource without creating billable cloud infrastructure.

---

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Configuration Overview](#configuration-overview)
- [Lab Walkthrough & Commands](#lab-walkthrough--commands)
  - [Lab A & B — Initialize, Plan, and Apply](#lab-a--b--initialize-plan-and-apply)
  - [Lab C — Update Configuration and Re-Apply](#lab-c--update-configuration-and-re-apply)
  - [Lab D — Inspect Terraform State](#lab-d--inspect-terraform-state)
  - [Cleanup & Cost Safety](#cleanup--cost-safety)
- [Security & `.gitignore` Best Practices](#security--gitignore-best-practices)
- [Key Interview Q&A](#key-interview-qa)
- [Completion Checklist](#completion-checklist)

---

## Learning Objectives

- **Explain Infrastructure as Code (IaC):** Articulate declarative infrastructure provisioning and its operational benefits.
- **Core Building Blocks:** Understand and configure Terraform **providers**, **resources**, **variables**, **outputs**, and **state**.
- **Standard Lifecycle:** Execute the end-to-end workflow: `init` → `fmt` → `validate` → `plan` → `apply` → `destroy`.
- **State Management:** Inspect Terraform state safely via the CLI and understand why state files must be protected from exposure and manual edits.

---

## Project Structure

```text
day51-terraform/
├── main.tf                 # Primary Terraform configuration (provider, variable, resource, output)
├── .terraform.lock.hcl     # Dependency lock file recording provider versions and hashes (committed)
├── .gitignore              # Excludes local working directories, state files, and secret variable files
└── README.md               # Project documentation, deliverables, and interview notes
```

> **Note:** Local provider caches (`.terraform/`), state files (`terraform.tfstate*`), and generated artifacts (`hello.txt`) are intentionally excluded from version control.

---

## Prerequisites

- **Terraform CLI** (`v1.0+`) installed via the [official HashiCorp installation guide](https://hashicorp.com/install).
- Verify your installation:

```bash
terraform version
```

---

## Configuration Overview

The `main.tf` file defines four core Terraform constructs:

| Block Type | Identifier | Purpose |
| :--- | :--- | :--- |
| `terraform` / `provider` | `hashicorp/local` (`~> 2.5`) | Declares required provider version constraints and configures the local plugin. |
| `variable` | `var.project_name` | Parameterizes the project name so values can be updated cleanly without hardcoding. |
| `resource` | `local_file.welcome` | Declares the desired state of `hello.txt` and its rendered content. |
| `output` | `file_path` / `file_content` | Exposes key resource attributes to the CLI after `terraform apply` completes. |

---

## Lab Walkthrough & Commands

### Lab A & B — Initialize, Plan, and Apply

1. Navigate to the project directory and ensure `main.tf` is configured with the `hashicorp/local` provider (`~> 2.5`) to manage `hello.txt`.
2. Initialize the working directory (downloads the provider plugin and generates `.terraform.lock.hcl`), format the HCL code, and validate syntax:

```bash
terraform init
terraform fmt
terraform validate
```

3. Preview the execution plan (proposes `1 to add, 0 to change, 0 to destroy`):

```bash
terraform plan
```

4. Apply the configuration after reviewing the execution plan:

```bash
terraform apply
```

5. Verify the exported output values and the generated file:

```bash
terraform output
cat hello.txt
```

---

### Lab C — Update Configuration and Re-Apply

1. Modify the default value of `var.project_name` in `main.tf`.
2. Format, validate, and preview the resulting diff:

```bash
terraform fmt
terraform validate
terraform plan
```

> **Why Terraform Proposes an Update:** Terraform compares the desired state defined in `main.tf` (the `content` attribute referencing the updated variable) against the current state recorded in `terraform.tfstate` and detects an in-place modification (`~ update in-place`).

3. Apply the approved plan and confirm the updated contents of `hello.txt`:

```bash
terraform apply
cat hello.txt
```

---

### Lab D — Inspect Terraform State

Use Terraform's state subcommands to inspect tracked resources safely without manually opening or editing `terraform.tfstate`:

```bash
terraform state list
terraform state show local_file.welcome
```

- **Resource Address:** `local_file.welcome` (follows `<resource_type>.<local_name>`)
- **Sample Tracked Attributes:** `filename`, `content`, `id`, `content_sha256`

---

### Cleanup & Cost Safety

Preview resource deletion and remove the managed local file to leave a clean workspace:

```bash
terraform plan -destroy
terraform destroy
```

---

## Security & `.gitignore` Best Practices

This repository uses the following `.gitignore` rules to prevent leaking sensitive state data or bloating commits with local cache binaries:

```gitignore
# Local Terraform working directory
.terraform/

# State files (contain sensitive plain-text metadata)
*.tfstate
*.tfstate.*
*.tfstate.backup

# Crash logs and secret variable overrides
crash.log
*.tfvars
!example.tfvars
```

### Why `terraform.tfstate` Must Be Protected

- **Sensitive Data Exposure:** Terraform state stores complete resource attributes in plain text, which in real environments can include passwords, private keys, API tokens, database connection strings, and internal network metadata.
- **State Corruption Risk:** Manually editing or overwriting state files desynchronizes Terraform from actual infrastructure, causing configuration drift or unintended resource deletion.
- **Production Standard:** In collaborative or production workflows, always store state in a secure remote backend (such as **AWS S3** with server-side encryption, versioning, and state locking) rather than committing it to Git.

---

## Key Interview Q&A

| Question | Summary Answer |
| :--- | :--- |
| **1. What is Infrastructure as Code (IaC)?** | Managing and provisioning infrastructure through declarative, version-controlled configuration files rather than manual console clicks. |
| **2. What is a Terraform provider?** | A plugin that enables Terraform to interact with APIs of cloud platforms, SaaS tools, or local systems (e.g., `hashicorp/aws`, `hashicorp/local`). |
| **3. Resource vs. Data Source?** | A `resource` creates, updates, and deletes infrastructure owned by Terraform; a `data` source is read-only and queries existing infrastructure managed elsewhere. |
| **4. What is Terraform state?** | A JSON mapping (`terraform.tfstate`) that tracks real-world resources managed by your configuration, along with their metadata and dependency graph. |
| **5. What does `terraform plan` do?** | Compares desired configuration against current state and real infrastructure to generate a dry-run execution preview without making changes. |
| **6. Why review a plan before `apply`?** | To verify additions (`+`), in-place updates (`~`), and destructive replacements (`-/+`) before modifying or deleting live infrastructure. |
| **7. What is `.terraform.lock.hcl` used for?** | Locks exact provider versions and cryptographic checksums so every developer and CI/CD pipeline uses identical provider binaries. |

---

## Completion Checklist

- [x] Explained IaC, providers, resources, variables, outputs, and state.
- [x] Executed `terraform init`, `fmt`, `validate`, and `plan`.
- [x] Reviewed execution plans prior to running `apply`.
- [x] Inspected outputs and state safely via CLI (`terraform state list` / `show`).
- [x] Destroyed the lab resource cleanly using `terraform destroy`.
