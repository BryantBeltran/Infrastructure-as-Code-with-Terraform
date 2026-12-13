# Lab 04: Infrastructure as Code with Terraform

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)

Walkthrough link: [Lab 04 Walkthrough](https://www.loom.com/share/cfc4cf5fb28d4534b0e77124b1c61140)

Using Terraform in Azure Cloud Shell, I deployed a resource group, virtual network, and subnet from code, added a Network Security Group without touching existing resources, and removed everything with one command.

**Why it matters:** clicking through the portal is slow and leaves no record. Code can be reviewed, versioned in Git, and redeployed identically, which means fewer mistakes, faster recovery, and a full change history.

---

## Skills Demonstrated

| Skill | How it was applied |
|---|---|
| Infrastructure as Code | Azure networking defined in Terraform (HCL) |
| Terraform workflow | `init`, `plan`, `apply`, `destroy` |
| Dependency handling | Resource order inferred from references in code |
| Incremental change | Added one resource to a live environment |
| Secure practices | Version pinning, `.gitignore` for state, remote state design |

---

## Key Concepts

| Term | Meaning |
|---|---|
| **Declarative** | You describe the end result. Terraform works out the steps. |
| **Provider** | Plugin that turns Terraform code into cloud API calls. `azurerm` talks to Azure. |
| **State** | `terraform.tfstate`, Terraform's record of what it created. It compares code to state to decide what to change. |
| **Plan** | Read-only preview of what will be created, changed, or destroyed. |
| **Drift** | When real resources no longer match state, for example after a manual portal change. |

| Command | What it does | When to run it |
|---|---|---|
| `terraform init` | Downloads the provider and writes `.terraform.lock.hcl` | Once per project, and after changing providers |
| `terraform plan` | Previews changes | Before every apply |
| `terraform apply` | Makes the changes after you type `yes` | After reviewing the plan |
| `terraform destroy` | Deletes everything in state | When tearing down |

---

## Architecture

```mermaid
flowchart TB
    shell["Azure Cloud Shell (Bash)"]

    subgraph azure["Azure Subscription: East US"]
        subgraph rg["Resource Group: rg-lab04-tf-name"]
            subgraph vnet["VNet: vnet-terraform (10.0.0.0/16)"]
                snet["Subnet: snet-backend<br/>10.0.1.0/24"]
            end
            nsg["NSG: nsg-web<br/>Added in Phase 5"]
        end
    end

    shell -->|"azurerm provider"| rg
    nsg -.->|"Not attached in the original lab<br/>(see finding 4)"| snet
```

Terraform reads references such as `azurerm_resource_group.rg.name` to build the creation order. Independent resources are created in parallel. View the graph with `terraform graph`.

```mermaid
flowchart LR
    rg["azurerm_resource_group.rg"] --> vnet["azurerm_virtual_network.vnet"]
    vnet --> subnet["azurerm_subnet.subnet"]
    rg --> nsg["azurerm_network_security_group.nsg"]
```

---

## Setup

* An Azure subscription with [portal](https://portal.azure.com) access
* Nothing to install: **Azure Cloud Shell** includes Terraform and the Azure CLI

| Resource | Name |
|---|---|
| Resource group | `rg-lab04-tf-<yourname>` |
| Virtual network | `vnet-terraform` |
| Subnet | `snet-backend` |
| Network security group | `nsg-web` |
| Location | East US |

---

## Walkthrough

### Phase 1: Open Cloud Shell

1. Click the **>_** icon in the portal toolbar.
2. First time only: choose your subscription and click **Create** so files persist between sessions.
3. Select **Bash**.
4. Create a project folder:

   ```bash
   mkdir terraform-lab && cd terraform-lab
   ```

### Phase 2: Write the configuration

Run `code main.tf`, paste the following, and replace `<yourname>`:

```hcl
# 1. Provider requirements
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"   # Any 3.x release (see finding 3)
    }
  }
}

# features {} is required by azurerm, even when empty
provider "azurerm" {
  features {}
}

# 2. Resource group: every Azure resource lives in one
resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-<yourname>"
  location = "East US"
}

# 3. Virtual network: references the RG, so the RG is created first
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

# 4. Subnet: a /24 slice of the /16 VNet
resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

Save with **Ctrl + S**, close with **Ctrl + Q**, and check the file with `cat main.tf`.

### Phase 3: Deploy

```bash
terraform init      # Expect: Terraform has been successfully initialized!
terraform plan      # Expect: Plan: 3 to add, 0 to change, 0 to destroy.
terraform apply     # Type yes
```

Expect `Apply complete! Resources: 3 added, 0 changed, 0 destroyed.`

### Phase 4: Verify in the portal

1. Open **Resource groups** → `rg-lab04-tf-<yourname>`.
2. Only `vnet-terraform` is listed. Subnets live inside the VNet, not in the resource group list.
3. Open `vnet-terraform` → **Subnets** and confirm `snet-backend` with `10.0.1.0/24`.

### Phase 5: Add a resource

Append to `main.tf`:

```hcl
# 5. Network Security Group: inbound and outbound firewall rules
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

```bash
terraform plan      # Expect: Plan: 1 to add, 0 to change, 0 to destroy.
terraform apply
```

**Key point:** the plan adds only the NSG. Terraform compared the code to state, saw the existing resources were unchanged, and left them alone. The resource group now lists `vnet-terraform` and `nsg-web`.

### Phase 6: Destroy

```bash
terraform destroy   # Expect: 4 to destroy. Type yes
```

Confirm the resource group is gone from **Resource groups**.

> **Warning:** `destroy` permanently deletes everything in state. Read the plan before typing `yes`.

Use `destroy` rather than deleting in the portal. Portal deletions cause drift, and the next plan will try to recreate the missing resources.

---

## Extended: Production-Ready Version

The lab uses one file with hardcoded values. Below is how I would structure it for a real repository. It addresses findings 2–7 in the [security review](#security-review).

```text
lab04-terraform/
├── .gitignore
├── .terraform.lock.hcl      # Commit this: locks exact provider versions
├── versions.tf              # Terraform and provider versions
├── providers.tf             # Provider configuration
├── variables.tf             # Inputs with validation
├── main.tf                  # Resources
├── outputs.tf               # Values shown after apply
└── terraform.tfvars.example # Sample inputs (real .tfvars stays out of Git)
```

<details>
<summary><strong>versions.tf</strong></summary>

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```
</details>

<details>
<summary><strong>providers.tf</strong></summary>

```hcl
# azurerm 4.x requires a subscription ID. Supply it through the
# ARM_SUBSCRIPTION_ID environment variable so no IDs live in code:
#   export ARM_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"
provider "azurerm" {
  features {}
}
```
</details>

<details>
<summary><strong>variables.tf</strong></summary>

```hcl
variable "owner" {
  description = "Short owner name used in resource names and tags (lowercase letters and digits)."
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9]{2,12}$", var.owner))
    error_message = "owner must be 2 to 12 lowercase letters or digits."
  }
}

variable "location" {
  description = "Azure region for all resources."
  type        = string
  default     = "eastus"
}

variable "vnet_address_space" {
  description = "Address space for the virtual network."
  type        = list(string)
  default     = ["10.0.0.0/16"]
}

variable "backend_subnet_prefix" {
  description = "Address prefix for the backend subnet. Must fall inside vnet_address_space."
  type        = string
  default     = "10.0.1.0/24"

  validation {
    condition     = can(cidrhost(var.backend_subnet_prefix, 0))
    error_message = "backend_subnet_prefix must be a valid CIDR block."
  }
}

variable "extra_tags" {
  description = "Additional tags merged onto every resource."
  type        = map(string)
  default     = {}
}
```
</details>

<details>
<summary><strong>main.tf</strong></summary>

```hcl
locals {
  tags = merge(
    {
      project     = "lab04"
      environment = "lab"
      owner       = var.owner
      managed_by  = "terraform"
    },
    var.extra_tags
  )
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-${var.owner}"
  location = var.location
  tags     = local.tags
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = var.vnet_address_space
  tags                = local.tags
}

resource "azurerm_subnet" "backend" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = [var.backend_subnet_prefix]
}

# Named for the subnet it protects. Default NSG rules already deny
# inbound internet traffic; add explicit rules as workloads arrive.
resource "azurerm_network_security_group" "backend" {
  name                = "nsg-backend"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  tags                = local.tags
}

# Without this association the NSG exists but filters nothing.
resource "azurerm_subnet_network_security_group_association" "backend" {
  subnet_id                 = azurerm_subnet.backend.id
  network_security_group_id = azurerm_network_security_group.backend.id
}
```
</details>

<details>
<summary><strong>outputs.tf</strong></summary>

```hcl
output "resource_group_name" {
  description = "Name of the lab resource group."
  value       = azurerm_resource_group.rg.name
}

output "vnet_id" {
  description = "Resource ID of the virtual network."
  value       = azurerm_virtual_network.vnet.id
}

output "backend_subnet_id" {
  description = "Resource ID of the backend subnet."
  value       = azurerm_subnet.backend.id
}

output "backend_nsg_id" {
  description = "Resource ID of the backend NSG."
  value       = azurerm_network_security_group.backend.id
}
```
</details>

<details>
<summary><strong>terraform.tfvars.example</strong></summary>

```hcl
owner    = "jhante"
location = "eastus"
```
</details>

<details>
<summary><strong>.gitignore</strong></summary>

```gitignore
# Local provider cache
.terraform/

# State files can contain secrets and resource details. Never commit them.
*.tfstate
*.tfstate.*

# Saved plans can also contain sensitive values
*.tfplan
tfplan

# Real variable files (keep the .example file)
*.tfvars
*.tfvars.json

# Crash logs and local overrides
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
.terraformrc
terraform.rc
```
</details>

### Workflow

```bash
export ARM_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"
cp terraform.tfvars.example terraform.tfvars   # then edit owner

terraform init
terraform fmt -check        # Check formatting
terraform validate          # Catch errors before calling Azure
terraform plan -out=tfplan  # Save the reviewed plan
terraform apply tfplan      # Apply exactly that plan
```

Expect **5 to add**: the NSG-to-subnet link counts as its own resource.

### Remote state

Local state has no locking, history, or backup. For shared work, store it in Azure Storage and sign in with Entra ID instead of storage keys.

```mermaid
flowchart LR
    subgraph local["Lab: local state"]
        cs["Cloud Shell"] --> lf[("terraform.tfstate<br/>No lock, no history")]
    end

    subgraph remote["Production: remote state"]
        dev["Engineer or CI pipeline<br/>Entra ID identity"] -->|"Storage Blob Data Contributor"| blob[("Azure Blob: tfstate<br/>Locking, versioning<br/>Storage keys disabled")]
    end
```

Create the storage once:

```bash
NAME="<yourname>"
STATE_RG="rg-tfstate-${NAME}"
STATE_SA="sttfstate${NAME}$RANDOM"    # globally unique, lowercase

az group create -n "$STATE_RG" -l eastus
az storage account create -n "$STATE_SA" -g "$STATE_RG" -l eastus \
  --sku Standard_LRS --min-tls-version TLS1_2 \
  --allow-blob-public-access false --allow-shared-key-access false
az storage account blob-service-properties update -n "$STATE_SA" -g "$STATE_RG" \
  --enable-versioning true

az role assignment create \
  --assignee "$(az ad signed-in-user show --query id -o tsv)" \
  --role "Storage Blob Data Contributor" \
  --scope "$(az storage account show -n "$STATE_SA" -g "$STATE_RG" --query id -o tsv)"

sleep 60   # allow the role assignment to propagate
az storage container create -n tfstate --account-name "$STATE_SA" --auth-mode login
echo "Storage account: $STATE_SA"
```

Add this to `versions.tf`, then run `terraform init -migrate-state`:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate-<yourname>"
    storage_account_name = "<storage-account-from-above>"
    container_name       = "tfstate"
    key                  = "lab04.terraform.tfstate"
    use_azuread_auth     = true
  }
}
```

---

## Validation

| # | Test | Command | Expected result |
|---|---|---|---|
| 1 | Init | `terraform init` | `Terraform has been successfully initialized!` |
| 2 | First plan | `terraform plan` | `3 to add, 0 to change, 0 to destroy` |
| 3 | Tracked in state | `terraform state list` | RG, VNet, subnet |
| 4 | Subnet in Azure | `az network vnet subnet show -g rg-lab04-tf-<yourname> --vnet-name vnet-terraform -n snet-backend --query addressPrefix -o tsv` | `10.0.1.0/24` |
| 5 | No unexpected changes | `terraform plan` right after apply | `No changes.` |
| 6 | Incremental change | Add NSG, then `terraform plan` | `1 to add` |
| 7 | Drift (optional) | Add a tag in the portal, then `terraform plan` | Plan removes the tag |
| 8 | Teardown | `terraform destroy`, then `az group exists -n rg-lab04-tf-<yourname>` | `4 destroyed` and `false` |

Test 5 matters most: a second plan with no code changes must show nothing to do. That proves the code is the single source of truth.

### Proof of completion

<!-- Replace these with your own screenshots -->
| Initial plan | Apply complete |
|---|---|
| ![terraform plan](images/tf-plan-3-add.png) | ![terraform apply](images/tf-apply-complete.png) |

| Incremental plan (1 to add) | Destroy complete |
|---|---|
| ![incremental plan](images/tf-plan-1-add.png) | ![terraform destroy](images/tf-destroy-complete.png) |

---

## Security Review

| # | Finding | Risk | Fix |
|---|---|---|---|
| 1 | State stored locally | **Medium** (High once secrets are involved). State is plain text and can hold passwords; no locking or backup. | [Remote state](#remote-state) |
| 2 | Nothing stops state or plan files reaching GitHub | **High** for a public repo | Commit the `.gitignore` before the first push. Commit `.terraform.lock.hcl`. |
| 3 | Provider pinned to `~> 3.0` | **Medium.** This means 3.x only, an old major version. 4.x has been current since 2024; 5.0 shipped July 2026. | Pin `~> 4.0` (or 5.x after reading its upgrade guide) and set `required_version`. |
| 4 | `nsg-web` is not attached to a subnet | **Medium.** An unattached NSG filters nothing, giving false confidence. | Add the subnet association and name the NSG after what it protects. |
| 5 | Hardcoded values | **Low.** Invites copy-paste mistakes. | Variables with validation plus `.tfvars` |
| 6 | Apply without a saved plan | **Low.** Applied changes may differ from reviewed ones. | `plan -out=tfplan`, then `apply tfplan` |
| 7 | No tags | **Low.** No owner or cost tracking. | Shared tag map on every resource |
| 8 | Runs as your personal account, likely Owner | **Medium.** A mistake or stolen session affects the whole subscription. | In CI, use a dedicated identity via GitHub OIDC, limited to Contributor on the target resource group. |
| 9 | No automated code scanning | **Low** | Add `tflint` and Checkov or Trivy to the pipeline |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `A resource with the ID ... already exists` | Resource exists but is not in state | Use a unique name, delete it, or run `terraform import` |
| `terraform: command not found` | Cloud Shell session issue | Reopen Cloud Shell |
| `Argument or block definition required` | Missing `}` or `"` | Check the reported line; `terraform fmt` helps |
| `subscription_id is a required provider property` | azurerm 4.x needs a subscription ID | `export ARM_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"` |
| Apply fails partway | Temporary API error or quota | Run `terraform apply` again; it creates only what is missing |
| `Error acquiring the state lock` | An earlier run was interrupted | Confirm nothing else is running, then `terraform force-unlock <LOCK_ID>` |
| Ctrl + Q does not close the editor | Browser captures the shortcut | Click **X** in the editor |

---

## Cost

The resource group, VNet, subnet, and NSG are free. The Cloud Shell and remote state storage accounts cost a few cents a month each.

---

## Lessons Learned

* **Code makes environments repeatable.** The same file builds the same result every time.
* **Read every plan.** It is where you catch an accidental delete.
* **Protect state like a secret.** It never belongs in Git.
* **Creating a control is not enforcing it.** An unattached NSG does nothing.
* **Version pins need upkeep.** This lab's pin fell two major versions behind.

## Next Steps

* Move state to the remote backend
* Rebuild Labs 02 and 03 as reusable Terraform modules
* Add a GitHub Actions pipeline: `fmt` → `validate` → `tflint` → `plan` on pull request, `apply` on merge, using OIDC
* Fail builds on insecure configuration with Checkov or Trivy

---

## References

* [Terraform on Azure](https://learn.microsoft.com/azure/developer/terraform/)
* [AzureRM provider docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
* [Terraform version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)
* [Store Terraform state in Azure Storage](https://learn.microsoft.com/azure/developer/terraform/store-state-in-azure-storage)
* [AzureRM provider 5.0 announcement](https://www.hashicorp.com/blog/terraform-azurerm-provider-50-now-generally-available)
