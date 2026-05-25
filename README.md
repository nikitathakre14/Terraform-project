 Overview
This project provisions a custom AWS VPC infrastructure using Terraform with:

✅ 2 Public Subnets (Multi-AZ)
✅ 2 Private Subnets (Multi-AZ)
✅ Internet Gateway
✅ Single NAT Gateway (only in one AZ)
✅ Route Tables & Associations
✅ Modular Terraform design
✅ Workspace-based environment separation


🏗️ Architecture
                   Internet Gateway
                          │
        ┌─────────────────┴─────────────────┐
        │                                   │
 Public Subnet (AZ1)                Public Subnet (AZ2)
        │
        │        NAT Gateway (ONLY in AZ1)
        └───────────────┬───────────────
                        │
        ┌───────────────┴───────────────┐
        │                               │
 Private Subnet (AZ1)         Private Subnet (AZ2)
        │                               │
        └──────→ Route to NAT Gateway (AZ1)


📌 Key Design Decision
✅ Single NAT Gateway (AZ1 only)

NAT Gateway is deployed only in Public Subnet AZ1
Both private subnets route internet traffic through this NAT


🔄 Traffic Flow

Private Subnet AZ1 → NAT (AZ1) → Internet ✅
Private Subnet AZ2 → NAT (AZ1) → Internet ✅ (cross-AZ)


⚖️ Trade-offs
✅ Advantages
💰 Cost optimization (only one NAT Gateway)
Simple architecture
Suitable for:
Dev/Test environments
Small-scale applications

⚠️ Limitations
Cross-AZ data transfer cost (AZ2 → AZ1)
Single point of failure
If AZ1/NAT fails → no internet for private subnets

📂 Project Structure
terraform-project/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
│
├── modules/
│   └── vpc/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf


⚙️ Prerequisites
Terraform ≥ 1.x
AWS CLI configured (aws configure)
IAM permissions for VPC resources


▶️ Usage
1. Initialize
terraform init

2. Create Workspace
terraform workspace new dev
terraform workspace select dev

4. Plan
terraform plan

5. Apply
   terraform apply

6. Destroy
 terraform destroy
