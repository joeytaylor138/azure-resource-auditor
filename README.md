# Azure Resource Auditor

An automated cloud security auditing tool that scans Azure resources for misconfigurations and security vulnerabilities, generates a dated report, and uploads it to Azure Blob Storage.

## What It Does

- Audits Azure Storage Accounts for public access, HTTPS enforcement, and TLS version
- Audits Network Security Groups for dangerously open inbound rules
- Audits Resource Groups for missing tags
- Generates a dated CSV report of all findings with severity ratings
- Uploads the report to Azure Blob Storage automatically

## Technologies Used

- **Python** — Core scripting language
- **Azure SDK for Python** — Resource, Storage, and Network management clients
- **Azure Identity** — Secure credential handling via Azure CLI
- **Azure Blob Storage** — Cloud storage for audit reports
- **GitHub Actions** — CI/CD pipeline for scheduled automation

## Security Checks

| Resource Type | Check | Severity |
|---|---|---|
| Storage Account | Public Blob Access | High |
| Storage Account | HTTPS Only Enforcement | High |
| Storage Account | Minimum TLS Version | Medium |
| Network Security Group | Open Inbound Rules | Critical |
| Resource Group | Tags Applied | Low |

## How It Works

1. Authenticates to Azure using the Azure CLI credential
2. Scans all Storage Accounts, Network Security Groups, and Resource Groups in the subscription
3. Evaluates each resource against security best practices
4. Generates a dated CSV report (e.g. `azure_audit_2026-03-07.csv`) with findings and severity ratings
5. Uploads the report to Azure Blob Storage for centralized storage and review

## Output

The CSV report contains the following fields:

| Field | Description |
|---|---|
| Resource Type | Type of Azure resource scanned |
| Resource Name | Name of the specific resource |
| Resource Group | Resource group the resource belongs to |
| Check | The specific security check performed |
| Status | PASS or FAIL with details |
| Severity | Critical, High, Medium, Low, or OK |

## Setup

### Prerequisites

- Python 3.11+
- Azure CLI installed and authenticated (`az login`)
- An Azure subscription with resources to audit
- An Azure Storage Account with a container for storing reports

### Install Dependencies

```bash
pip install azure-mgmt-resource azure-mgmt-storage azure-mgmt-network azure-mgmt-subscription azure-identity azure-storage-blob
```

### Configuration

Set your Azure connection string as an environment variable:

```bash
export AZURE_CONNECTION_STRING="your_connection_string_here"
```

Update the following variables in the script:

```python
SUBSCRIPTION_ID = "your_subscription_id"
CONTAINER_NAME = "your_container_name"
```

### Run Locally

```bash
python azure_auditor.py
```

## Example Output

```
Starting Azure Resource Audit...
Checking storage accounts...
Checking network security groups...
Checking resource groups...
Writing 5 findings to azure_audit_2026-03-07.csv...
CSV created.
Uploading to Azure Blob Storage...
Uploaded azure_audit_2026-03-07.csv to Azure container 'python-jobs'

Audit Complete — 5 total findings
Critical: 0 | High: 0 | Medium: 0 | Low: 2
```

## Automated Scheduling

This project can be run on a schedule using GitHub Actions. Add a `scraper.yml` workflow file to `.github/workflows/` and set your Azure connection string as a GitHub secret named `AZURE_CONNECTION_STRING`.

## Why This Project

This project was built to develop hands-on experience with cloud security principles including resource misconfiguration detection, secure credential management, and automated security reporting — core skills for a Cloud Security Engineer role.
