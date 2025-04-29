# Getting Started with CloudOpsAI

## Prerequisites

- AWS Account with appropriate permissions
- Python 3.12+
- Terraform 1.5+
- AWS CLI configured

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/GIALaboratory/CloudOpsAI.git
cd CloudOpsAI
```

2. Initialize the project:

```bash
source ./scripts/init.sh
```

3. Configure AWS credentials:

```bash
aws configure
```

4. Deploy infrastructure:

```bash
cd terraform
terraform init
terraform apply
```

## Initial Configuration

1. Create your first rule in `config/rules.yaml`:

```yaml
rules:
  - name: "HighCPU_Alert"
    trigger:
      metric: "CPUUtilization"
      threshold: 90
    actions:
      - type: "notify"
        channel: "slack"
```

2. Upload configuration:

```bash
aws s3 cp config/rules.yaml s3://your-bucket/config/
```
