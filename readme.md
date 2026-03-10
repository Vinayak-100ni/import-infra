# Azure Infrastructure → Terraform Import Guide

Complete step-by-step guide to import existing Azure infrastructure into Terraform using WSL Ubuntu.

---

## Prerequisites

- Windows with WSL Ubuntu installed
- Azure CLI installed in WSL
- Terraform installed in WSL

---

## Part 1 — Reset WSL Password (if needed)

If you forgot your WSL Ubuntu password:

**1. Open PowerShell as Administrator (NOT WSL) and run:**
```powershell
wsl -d Ubuntu -u root
```

**2. Inside WSL as root, reset your password:**
```bash
passwd your-username
```

**3. Exit and reopen WSL normally:**
```bash
exit
```
Then reopen WSL:
```powershell
wsl -d Ubuntu
```

---

## Part 2 — Install aztfexport in WSL

**1. Install unzip:**
```bash
sudo apt-get install unzip -y
```

**2. Create local bin folder:**
```bash
mkdir -p ~/.local/bin
```

**3. Download aztfexport:**
```bash
curl -sSL -o aztfexport.zip https://github.com/Azure/aztfexport/releases/download/v0.15.0/aztfexport_v0.15.0_linux_amd64.zip
```

**4. Unzip and make executable:**
```bash
unzip aztfexport.zip -d ~/.local/bin/
chmod +x ~/.local/bin/aztfexport
```

**5. Add to PATH:**
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**6. Verify installation:**
```bash
aztfexport --help
terraform -version
```

---

## Part 3 — Login to Azure

**1. Login:**
```bash
az login
```
This will give you a browser link — open it and sign in with your Azure account.

**2. Set your subscription:**
```bash
az account set --subscription f3d203d7-a878-4a98-889d-3db57315cfce
```

**3. Verify correct subscription:**
```bash
az account show
```

---

## Part 4 — Export Azure Resource Group into Terraform

**1. Create a clean working folder:**
```bash
mkdir ~/import-infra && cd ~/import-infra
```

**2. Set subscription via environment variable:**
```bash
export AZTFEXPORT_SUBSCRIPTION_ID="f3d203d7-a878-4a98-889d-3db57315cfce"
```

**3. Run aztfexport on your resource group:**
```bash
aztfexport resource-group -n vinayak-terraform
```

This will:
- Scan every resource in the `vinayak-terraform` resource group
- Auto-generate all `.tf` files
- Populate `terraform.tfstate` automatically

> ⏳ This may take a few minutes depending on how many resources you have.

---

## Part 5 — Validate the Import

```bash
cd ~/import-infra
terraform init
terraform plan
```

✅ You want to see **"No changes"** — this means Terraform has adopted your existing infrastructure perfectly.

If you see drift (small differences), update the `.tf` files to match your real Azure values until plan shows **"No changes"**.

---

## Part 6 — Copy Files to Windows Desktop

```bash
cp -r ~/import-infra /mnt/c/Users/user/Desktop/import-infra-done
```

---

## Part 7 — Day-to-Day Terraform Workflow

Once imported, all future changes go through Terraform:

```bash
# 1. Edit your .tf files with the desired changes

# 2. Preview what will change (safe, nothing is modified)
terraform plan

# 3. Apply changes to real Azure infrastructure
terraform apply
```

### What the symbols mean in `terraform plan`

| Symbol | Meaning | Risk |
|---|---|---|
| `+` | Create new resource | Safe |
| `~` | Update in-place | Safe |
| `-` | Destroy resource | ⚠️ Careful |
| `-/+` | Destroy and recreate | ⚠️ Possible downtime |

---

## ⚠️ Important Rules

- **Never** change resources manually in Azure Portal after Terraform manages them — Terraform will revert them on next apply
- Always run `terraform plan` before `terraform apply`
- If someone makes a manual change in Portal and you want to keep it, run `terraform refresh` to sync state
- Store your `terraform.tfstate` remotely in Azure Blob Storage for team use — never commit it to Git

---

## Resources Covered

| Azure Resource | Terraform Resource |
|---|---|
| Virtual Network | `azurerm_virtual_network` |
| Subnets | `azurerm_subnet` |
| Storage Account | `azurerm_storage_account` |
| Log Analytics Workspace | `azurerm_log_analytics_workspace` |
| Databricks Workspace | `azurerm_databricks_workspace` |
| Azure Monitor | `azurerm_monitor_diagnostic_setting` |

---

## Useful Commands Reference

```bash
# Check what's in your state
terraform state list

# Show details of a specific resource
terraform state show <resource_address>

# Remove a resource from state (without deleting it in Azure)
terraform state rm <resource_address>

# Sync state with real Azure infra
terraform refresh

# Target a specific resource only
terraform apply -target=azurerm_virtual_network.main
```
