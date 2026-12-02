# CICD-IAC | CI/CD & Infrastructure as Code on AWS

**Automating AWS Infrastructure Provisioning using Terraform, GitHub Actions and Amazon EKS**

[![Terraform](https://img.shields.io/badge/Terraform-1.6.3-7B42BC?logo=terraform)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)](https://aws.amazon.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions)](https://github.com/features/actions)
[![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?logo=kubernetes)](https://kubernetes.io/)

## 📌 Project Overview

CICD-IAC is a DevOps project focused on automating cloud infrastructure provisioning using **Infrastructure as Code (IaC)** and **Continuous Integration and Continuous Deployment (CI/CD)** practices.

The project uses Terraform to provision AWS infrastructure, including a Virtual Private Cloud (VPC), public and private subnets, and an Amazon Elastic Kubernetes Service (EKS) cluster.

GitHub Actions automates Terraform initialization, formatting, validation, planning and infrastructure deployment.

The infrastructure supports the VProfile social networking web application deployment architecture.

## 🎯 Project Objectives

- Automate AWS infrastructure provisioning using Terraform.
- Implement Infrastructure as Code (IaC).
- Configure CI/CD automation using GitHub Actions.
- Create a scalable AWS networking environment.
- Provision and manage an Amazon EKS cluster.
- Maintain Terraform state remotely using an AWS S3 backend.
- Reduce manual infrastructure configuration and deployment efforts.

## 🏗️ Project Architecture

The project follows an automated infrastructure provisioning workflow.

```mermaid
flowchart TD
    A["Developer"] --> B["GitHub Repository"]
    B --> C["GitHub Actions"]
    C --> D["Terraform Init"]
    D --> E["Terraform Format"]
    E --> F["Terraform Validate"]
    F --> G["Terraform Plan"]
    G --> H["Terraform Apply"]
    H --> I["AWS Cloud"]
    I --> J["VPC"]
    J --> K["Public and Private Subnets"]
    K --> L["Amazon EKS Cluster"]
    L --> M["Managed Node Groups"]
    H --> N["Amazon S3 State Backend"]
```

### Infrastructure Architecture

The AWS infrastructure consists of:

- **Amazon VPC:** Provides an isolated networking environment.
- **Public Subnets:** Used for internet-facing resources and load balancers.
- **Private Subnets:** Used for EKS worker nodes.
- **Internet Gateway:** Provides internet connectivity to public subnets.
- **NAT Gateway:** Enables outbound internet access from private subnets.
- **Amazon EKS:** Provides managed Kubernetes cluster infrastructure.
- **Managed Node Groups:** Run Kubernetes workloads.
- **Amazon S3:** Stores Terraform remote state.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS | Cloud infrastructure |
| Terraform | Infrastructure as Code |
| GitHub Actions | CI/CD automation |
| Amazon VPC | Network isolation |
| Amazon EKS | Kubernetes orchestration |
| Amazon S3 | Terraform remote state |
| Kubernetes | Container orchestration |
| NGINX Ingress | Application ingress management |
| Git & GitHub | Version control |

## ☁️ AWS Infrastructure Details

### 1. Virtual Private Cloud (VPC)

The Terraform configuration provisions a VPC with the following configuration:

| Configuration | Value |
|---|---|
| VPC CIDR | `172.20.0.0/16` |
| Availability Zones | 3 |
| Private Subnets | 3 |
| Public Subnets | 3 |
| NAT Gateway | Single NAT Gateway |
| DNS Hostnames | Enabled |
| AWS Region | `us-east-2` |

### 2. Amazon EKS Cluster

The project provisions an Amazon EKS cluster with the following configuration:

| Configuration | Value |
|---|---|
| Cluster Name | `vprofile-eks` |
| Kubernetes Version | `1.27` |
| Node Group Type | Managed Node Groups |
| Number of Node Groups | 2 |
| Instance Type | `t3.small` |
| Minimum Nodes per Group | 1 |
| Maximum Nodes per Group | 2 |
| Desired Nodes per Group | 1 |

### 3. Terraform Remote State

Terraform state is configured with an Amazon S3 backend.

Remote state helps maintain infrastructure state centrally and supports collaboration.

The backend configuration uses:
- Bucket: `gitops-mp-bucket` (replace with your own bucket if needed).
- Key: `terraform.tfstate`
- Region: `us-east-2`

The S3 bucket must exist before Terraform initialization.

## 📂 Repository Structure

```text
CICD-IAC/
│
├── .github/
│   └── workflows/
│       └── terraform.yml
│
├── terraform/
│   ├── main.tf
│   ├── vpc.tf
│   ├── eks-cluster.tf
│   ├── terraform.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── docs/
│   └── CICD-IAC-Project-Report.pdf
│
├── README.md
├── blog.md
└── .gitignore
```

### Terraform Files Explanation

| File | Description |
|---|---|
| `main.tf` | Configures AWS and Kubernetes providers |
| `vpc.tf` | Creates VPC, subnets and networking resources |
| `eks-cluster.tf` | Creates Amazon EKS cluster and managed node groups |
| `terraform.tf` | Defines Terraform version, providers and S3 backend |
| `variables.tf` | Defines configurable input variables |
| `outputs.tf` | Exposes important infrastructure outputs |

## ⚙️ CI/CD Pipeline Using GitHub Actions

GitHub Actions automates the Terraform infrastructure workflow.

The workflow is configured in:

`.github/workflows/terraform.yml`

### Pipeline Stages

**1. Checkout Source Code**

GitHub Actions checks out the repository.

**2. Setup Terraform**

Installs Terraform version `1.6.3`.

**3. Terraform Init**

Initializes Terraform and configures the S3 backend.

**4. Terraform Format**

Checks whether Terraform configuration files follow standard formatting.

```bash
terraform fmt -check
```

**5. Terraform Validate**

Validates the Terraform configuration.

```bash
terraform validate
```

**6. Terraform Plan**

Generates an execution plan to preview infrastructure changes.

```bash
terraform plan -no-color -input=false -out planfile
```

**7. Terraform Apply**

Applies the Terraform execution plan automatically when changes are pushed to the `main` branch.

```bash
terraform apply -auto-approve -input=false -parallelism=1 planfile
```

**8. Configure Kubernetes Access**

After successful infrastructure provisioning, the workflow configures access to the EKS cluster using AWS CLI.

**9. Install NGINX Ingress Controller**

The workflow deploys the NGINX Ingress Controller into the Kubernetes cluster.

## 🚀 Installation and Setup

### Prerequisites

Before running this project, make sure you have:

- An AWS account.
- AWS IAM credentials with appropriate permissions.
- Terraform `1.6.3`.
- Git.
- AWS CLI.
- kubectl.
- A GitHub account.
- An existing S3 bucket for Terraform remote state.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CICD-IAC.git
```

```bash
cd CICD-IAC
```

### Step 2: Configure AWS Credentials

Configure your AWS CLI credentials:

```bash
aws configure
```

Provide your:
- AWS Access Key ID
- AWS Secret Access Key
- Default region: `us-east-2`

Never commit AWS credentials to GitHub.

### Step 3: Configure Terraform Backend

Ensure that your S3 bucket exists.

Review the backend configuration in:

```text
terraform/terraform.tf
```

If using a different bucket, update its configuration accordingly.

### Step 4: Initialize Terraform

```bash
cd terraform
terraform init
```

### Step 5: Format Terraform Files

```bash
terraform fmt -check
```

### Step 6: Validate Terraform Configuration

```bash
terraform validate
```

### Step 7: Generate Terraform Execution Plan

```bash
terraform plan
```

### Step 8: Provision AWS Infrastructure

After reviewing the plan and confirming that the resources are correct:

```bash
terraform apply
```

Type `yes` when Terraform asks for confirmation.

### Step 9: Configure Kubernetes Access

After successful EKS provisioning:

```bash
aws eks update-kubeconfig --region us-east-2 --name vprofile-eks
```

Verify the cluster nodes:

```bash
kubectl get nodes
```

## 🔐 GitHub Actions Secrets Configuration

To enable automated AWS infrastructure provisioning through GitHub Actions, configure the following repository secrets:

Navigate to:

**GitHub Repository → Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS IAM access key |
| `AWS_SECRET_ACCESS_KEY` | AWS IAM secret access key |
| `BUCKET_TF_STATE` | S3 bucket name for Terraform state |

These secrets are referenced by the GitHub Actions workflow.

**Security:** Never expose AWS credentials, Terraform state files or sensitive configuration files in a public repository.

## 📄 Project Documentation

The complete project report contains the detailed implementation, architecture, configurations and explanations.

📘 **[View Complete CI/CD and IaC Project Report (PDF)](docs/CICD-IAC-Project-Report.pdf)**

📝 **[Read the Project Implementation Blog](blog.md)**

## 🔄 Application Deployment Architecture

The broader VProfile project architecture also covers:

- Docker containerization.
- Amazon Elastic Container Registry (ECR).
- Kubernetes deployment.
- Helm charts.
- NGINX Ingress.
- MySQL.
- Memcached.
- RabbitMQ.

The application source code and application deployment configurations are maintained separately from this infrastructure repository.

## 💡 Key Learning Outcomes

Through this project, I gained practical understanding of:

- Infrastructure as Code using Terraform.
- AWS networking and cloud infrastructure.
- Amazon EKS and Kubernetes cluster provisioning.
- Terraform remote state management.
- CI/CD automation using GitHub Actions.
- Git and GitHub version control.
- Automated infrastructure validation and deployment.
- Cloud-native DevOps architecture.

## ⚠️ Important Notes

- AWS infrastructure resources may incur charges.
- Review Terraform plans before applying changes.
- Ensure the S3 backend bucket is configured correctly.
- Keep AWS credentials in GitHub Secrets or secure local credential storage.
- Destroy unused infrastructure to avoid unnecessary costs.

To remove infrastructure managed by Terraform:

```bash
terraform destroy
```

Review the destruction plan before confirming.

## 👨‍💻 Author

**Kundan Pawade**


GitHub: [Your GitHub Profile](https://github.com/kundanpawade)

---

⭐ If you find this project useful, consider giving this repository a star!

**Project:** CI/CD and Infrastructure as Code for VProfile Social Networking Website  
**Repository:** CICD-IAC
