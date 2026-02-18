# Azure Terraform Infrastructure

This project contains Terraform code to provision Azure infrastructure for the Capstone project, mirroring the AWS architecture.

## Architecture & Service Mapping

The infrastructure design follows a unified multi-cloud strategy. Below is the mapping of AWS services to their Azure equivalents used in this project:

| Feature / component | AWS Service | Azure Service | Module Name |
| :--- | :--- | :--- | :--- |
| **Networking** | VPC, Subnets, Internet Gateway, NAT Gateway | Virtual Network (VNet), Subnets, NSG | `vnet` |
| **Compute** | EC2 Instance | Virtual Machine (VM) | `vm` |
| **Container Orchestration** | EKS (Elastic Kubernetes Service) | AKS (Azure Kubernetes Service) | `aks` |
| **Container Registry** | ECR (Elastic Container Registry) | ACR (Azure Container Registry) | `acr` |
| **Storage** | S3 Bucket | Storage Account (Blob Storage) | `storage-accounts` |
| **Machine Learning** | SageMaker | Azure Machine Learning Workspace | `azure-ml-workspace` |
| **Security / Secrets** | IAM / Secrets Manager | Key Vault / Managed Identities | `keyvault` / `iam` (implicitly handled) |
| **Firewall** | Security Groups | Network Security Groups (NSG) | Embedded in `vm` |

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
- Valid Azure Subscription

## Project Structure

```
azure-terraform/
├── main.tf            # Root configuration wiring modules together
├── variables.tf       # Input variables
├── outputs.tf         # Output values (e.g., VM Public IP)
├── locals.tf          # Local values and naming conventions
├── modules/           # Reusable Terraform modules
│   ├── vnet/          # Network configuration
│   ├── vm/            # Compute configuration
│   ├── aks/           # Kubernetes cluster
│   ├── acr/           # Container registry
│   ├── storage-accounts/ # Storage
│   ├── keyvault/      # Secrets management
│   └── azure-ml-workspace/ # ML workspace
```

## Usage

1. **Initialize Terraform:**
   ```bash
   terraform init
   ```

2. **Validate Configuration:**
   ```bash
   terraform validate
   ```

3. **Plan Deployment:**
   ```bash
   terraform plan -var-file="terraform.tfvars"
   ```

4. **Apply Deployment:**
   ```bash
   terraform apply -var-file="terraform.tfvars"
   ```

## Connectivity Details

- **AKS & ACR**: The AKS cluster is automatically assigned the `AcrPull` role on the ACR, allowing it to pull container images without manual authentication.
- **VM Access**: The VM is provisioned with a Public IP and an NSG allowing inbound traffic on ports 22 (SSH) and 80 (HTTP).
- **ML Workspace**: Connected to the Storage Account and Key Vault as required dependencies.
