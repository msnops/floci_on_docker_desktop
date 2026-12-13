# Floci on Docker Desktop (AWS & Azure)

A step-by-step guide to installing and running **Floci AWS and Floci
Azure locally on Windows using Docker Desktop with the WSL 2 backend**.

This setup allows you to practise AWS and Azure CLI commands, test cloud
automation scripts, and experiment with Terraform without deploying
resources to actual cloud subscriptions.

## Architecture

Both emulators run as Docker containers on your Windows machine.

  -------------------------------------------------------------------------------------------------------------
  Service           Container         Endpoint                   Dashboard
  ----------------- ----------------- -------------------------- ----------------------------------------------
  Floci AWS         `floci-aws`       `http://localhost:4566`    [AWS
                                                                 Dashboard](http://localhost:4566/_floci/ui)

  Floci Azure       `floci-azure`     `https://localhost:4577`   [Azure
                                      (TLS enabled)              Dashboard](https://localhost:4577/_floci/ui)
  -------------------------------------------------------------------------------------------------------------

## Prerequisites

Install the following software before proceeding:

-   Windows 10/11
-   Windows Subsystem for Linux (WSL 2)
-   Docker Desktop
-   Git CLI
-   AWS CLI v2
-   Azure CLI
-   Floci CLI
-   Terraform CLI

------------------------------------------------------------------------

# Step 1: Install the Prerequisites

## 1.1 Install WSL

Open **Command Prompt (CMD) as Administrator** and run:

``` powershell
wsl --install
```

## 1.2 Install Git CLI

Download and install Git for Windows:

https://git-scm.com/install/windows

## 1.3 Install AWS CLI

Follow the official AWS installation guide:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Alternatively, install using Windows Package Manager:

``` powershell
winget install --exact --id Amazon.AWSCLI
```

## 1.4 Install Azure CLI

Official installation guide:

https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows

Install using Windows Package Manager:

``` powershell
winget install --exact --id Microsoft.AzureCLI
```

## 1.5 Install Floci CLI

Open PowerShell and run:

``` powershell
irm https://floci.io/install.ps1 | iex
```

Official repository:

https://github.com/floci-io/floci-cli

## 1.6 Install Terraform CLI

``` powershell
winget install --exact --id Hashicorp.Terraform
```

``` powershell
Get-ChildItem `
  "C:\Program Files",
  "C:\Program Files (x86)",
  "$env:LOCALAPPDATA\Microsoft\WinGet\Packages",
  "$env:ProgramFiles\WinGet\Links" `
  -Filter terraform.exe `
  -Recurse `
  -ErrorAction SilentlyContinue |
  Select-Object -ExpandProperty FullName
```

Copy the PATH from above command and replace `PASTE_FOLDER_PATH_HERE`

``` powershell
$terraformFolder = "PASTE_FOLDER_PATH_HERE"
```

``` powershell
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

[Environment]::SetEnvironmentVariable(
    "Path",
    "$userPath;$terraformFolder",
    "User"
)

$env:Path += ";$terraformFolder"
```

**Restart your PC** after completing the prerequisite installations if
required.

## 1.7 Verify all CLI's

Verify WSL installation:

``` powershell
wsl --version
wsl --status
```

Verify GIT installation:

``` powershell
git --version
```

Verify AWS installation:

``` powershell
aws --version
```

Verify AZ installation:

``` powershell
az version
```

Verify Floci installation:

``` powershell
floci version
```

Verify Terraform installation:

``` powershell
terraform --version
```

------------------------------------------------------------------------

# Step 2: Install Docker Desktop

Download Docker Desktop:

https://www.docker.com/products/docker-desktop/

1.  Download Docker Desktop for Windows.
2.  Run the downloaded `.exe` installer.
3.  Select the **WSL 2 backend** option.
4.  Complete the installation.
5.  Start Docker Desktop.
6.  Sign in or create a Docker account if prompted.

### Verify WSL 2 Integration

Open Docker Desktop.

Navigate to:

`Settings → General`

Ensure the following option is enabled:

`Use the WSL 2 based engine`

If you use a Linux distribution, navigate to:

`Settings → Resources → WSL Integration`

Enable integration for your preferred distribution.

------------------------------------------------------------------------

# Step 3: Verify Docker Installation

Open Docker Desktop.

At the bottom-right corner, click:

`Terminal → Enable`

Open the terminal and execute:

``` powershell
docker --version
docker compose version
```

Verify that Docker is running:

``` powershell
docker info
```

You should see Docker Engine information without any connection errors.

------------------------------------------------------------------------

# Step 4: Deploy Floci AWS and Azure Using Docker Compose

## 4.1 Create the Floci Directory

Choose a drive where you want to store your Floci configuration and
persistent data.

Example: `E:\Floci`

Open PowerShell:

``` powershell
mkdir E:\Floci
cd E:\Floci
```

Create separate directories for AWS and Azure data:

``` powershell
mkdir aws-data
mkdir azure-data
```

Directory structure:

``` text
E:\Floci
│
├── compose.yaml
│
├── aws-data/
│
└── azure-data/
```

## 4.2 Create Docker Compose Configuration

Create a file named `compose.yaml`:

``` powershell
notepad compose.yaml
```

Copy the following configuration:

``` yaml
services:

  floci-aws:
    image: floci/floci:latest
    container_name: floci-aws
    ports:
      - "4566:4566"
    volumes:
      - ./aws-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped

  floci-azure:
    image: floci/floci-az:latest
    container_name: floci-azure
    environment:
      - FLOCI_AZ_UI_PORT=4502
      - FLOCI_AZ_TLS_ENABLED=true
    ports:
      - "4577:4577"
    volumes:
      - ./azure-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
```

Save the file.

## 4.3 Pull the Latest Docker Images

Run:

``` powershell
docker compose pull
```

This downloads the Floci AWS and Azure images.

## 4.4 Start AWS and Azure Containers

Run:

``` powershell
docker compose up -d
```

## 4.5 Verify Container Status

Run:

``` powershell
docker ps
```

Expected containers:

``` text
CONTAINER ID   IMAGE                  STATUS
xxxxxxxx       floci/floci:latest     Up (healthy)
xxxxxxxx       floci/floci-az:latest  Up (healthy)
```

Check container logs:

``` powershell
docker compose logs -f
```

## 4.6 Access Floci Dashboards

Open the following URLs in Chrome:

**AWS Dashboard**

http://localhost:4566/\_floci/ui

**Azure Dashboard**

https://localhost:4577/\_floci/ui

Note: The Azure UI port is configured as `4502` internally in this
example. The public API/UI endpoint is exposed through port `4577`. If
your Floci version exposes the dashboard on a separate port, configure
and publish that port according to its current documentation.

------------------------------------------------------------------------

# Step 5: Connect to AWS Using PowerShell

Floci AWS exposes a local AWS-compatible endpoint.

Endpoint:

``` text
http://localhost:4566
```

## 5.1 Configure AWS Environment Variables

Open PowerShell and execute:

``` powershell
$env:AWS_ENDPOINT_URL = "http://localhost:4566"
$env:AWS_ACCESS_KEY_ID = "test"
$env:AWS_SECRET_ACCESS_KEY = "test"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

These credentials are for local emulator testing only.

## 5.2 Verify AWS Connectivity

Run:

``` powershell
aws sts get-caller-identity
```

If required, explicitly specify the endpoint:

``` powershell
aws sts get-caller-identity `
    --endpoint-url http://localhost:4566
```

## 5.3 Create an S3 Bucket

``` powershell
aws s3 mb s3://my-floci-test
```

## 5.4 List S3 Buckets

``` powershell
aws s3 ls
```

## 5.5 Upload a File to S3

Create a test file:

``` powershell
"Hello from Floci AWS" | Out-File hello.txt
```

Upload:

``` powershell
aws s3 cp hello.txt s3://my-floci-test/
```

Verify:

``` powershell
aws s3 ls s3://my-floci-test/
```

## 5.6 Test DynamoDB

``` powershell
aws dynamodb list-tables
```

## 5.7 Test SQS

Create an SQS queue:

``` powershell
aws sqs create-queue --queue-name my-test-queue
```

List queues:

``` powershell
aws sqs list-queues
```

------------------------------------------------------------------------

# Step 6: Connect to Azure Using PowerShell

Floci Azure exposes an Azure-compatible local endpoint.

Endpoint (TLS enabled):

``` text
https://localhost:4577
```

## 6.1 Enable HTTPS and trust the Floci AZ certificate

The Floci AZ container must be started with TLS enabled. The Compose
service should contain:

``` yaml
  floci-azure:
    image: floci/floci-az:latest
    container_name: floci-azure
    environment:
      - FLOCI_AZ_UI_PORT=4502
      - FLOCI_AZ_TLS_ENABLED=true
    ports:
      - "4577:4577"
    volumes:
      - ./azure-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
```

Apply the Compose change:

``` powershell
cd E:\Floci
docker compose up -d --force-recreate floci-azure
```

Download the local Floci AZ certificate:

``` powershell
cd E:\terraform

Invoke-WebRequest `
  -Uri "http://localhost:4577/_floci/tls-cert" `
  -OutFile ".\floci-az.crt"
```

Import the certificate into the current Windows user's Trusted Root
Certification Authorities store:

``` powershell
Import-Certificate `
  -FilePath "E:\terraform\floci-az.crt" `
  -CertStoreLocation "Cert:\CurrentUser\Root"
```

For Terraform and command-line tools that use OpenSSL certificate
settings, set:

``` powershell
$env:SSL_CERT_FILE = "E:\terraform\floci-az.crt"
```

Verify the HTTPS endpoint:

``` powershell
Invoke-RestMethod `
  "https://localhost:4577/metadata/endpoints?api-version=2022-09-01"
```

The certificate endpoint itself is downloaded over HTTP because it is
used to obtain the local CA certificate before HTTPS trust has been
configured. The Azure service endpoint should then be accessed over
HTTPS.

## 6.2 Configure Azure Storage Connection String

Run:

``` powershell
$env:AZURE_STORAGE_CONNECTION_STRING = "DefaultEndpointsProtocol=https;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=https://localhost:4577/devstoreaccount1;"
```

## 6.3 Create an Azure Blob Storage Container

``` powershell
az storage container create `
    --name myapp-data `
    --connection-string $env:AZURE_STORAGE_CONNECTION_STRING
```

## 6.4 List Blob Storage Containers

``` powershell
az storage container list `
    --connection-string $env:AZURE_STORAGE_CONNECTION_STRING `
    --output table
```

## 6.5 Create a Test File

``` powershell
New-Item -ItemType Directory -Force C:\FlociLab

"Hello from Floci Azure" |
    Set-Content C:\FlociLab\hello.txt
```

## 6.6 Upload a File to Blob Storage

``` powershell
az storage blob upload `
    --container-name myapp-data `
    --name hello.txt `
    --file C:\FlociLab\hello.txt `
    --connection-string $env:AZURE_STORAGE_CONNECTION_STRING `
    --overwrite true
```

## 6.7 List Uploaded Blobs

``` powershell
az storage blob list `
    --container-name myapp-data `
    --connection-string $env:AZURE_STORAGE_CONNECTION_STRING `
    --output table
```

## 6.8 Download a Blob

``` powershell
az storage blob download `
    --container-name myapp-data `
    --name hello.txt `
    --file C:\FlociLab\downloaded-hello.txt `
    --connection-string $env:AZURE_STORAGE_CONNECTION_STRING `
    --overwrite true
```

Verify:

``` powershell
Get-Content C:\FlociLab\downloaded-hello.txt
```

## 6.9 Configure Terraform for Floci AZ

Use the Floci AZ local development identity and the AzureRM provider's
Floci-compatible endpoint configuration. Do not put `https://` or a path
in `metadata_host`; use only the hostname and port.

Example provider configuration:

``` hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}

  use_cli = false

  environment   = "stack"
  metadata_host = "localhost:4577"

  subscription_id = "00000000-0000-0000-0000-000000000001"
  tenant_id       = "00000000-0000-0000-0000-000000000002"

  client_id     = "11111111-1111-1111-1111-111111111111"
  client_secret = "floci-az-dev-secret"
}
```

Set the certificate path in the same PowerShell session before running
Terraform:

``` powershell
$env:SSL_CERT_FILE = "E:\terraform\floci-az.crt"
```

Then initialise and validate:

``` powershell
terraform init
terraform fmt
terraform validate
terraform plan
```

These are local Floci development credentials, not real Azure
credentials. Confirm the supported resource types in the Floci AZ
compatibility documentation before adding more Terraform resources.

------------------------------------------------------------------------

# Step 7: Manage Floci Containers

Navigate to the Floci directory:

``` powershell
cd E:\Floci
```

## Check Running Containers

``` powershell
docker compose ps
```

## View Logs

``` powershell
docker compose logs -f
```

AWS logs:

``` powershell
docker compose logs -f floci-aws
```

Azure logs:

``` powershell
docker compose logs -f floci-azure
```

## Stop Containers

``` powershell
docker compose stop
```

## Start Containers Again

``` powershell
docker compose start
```

## Stop and Remove Containers

``` powershell
docker compose down
```

**Note:** `docker compose down` removes the containers and network, but
your bind-mounted `aws-data` and `azure-data` directories remain on
disk.

To remove the persistent data as well, manually delete those directories
only after confirming that you no longer need them.

------------------------------------------------------------------------

# Step 8: Troubleshooting

## Issue 1: Port 4566 is already in use

Check the process:

``` powershell
Get-NetTCPConnection -LocalPort 4566 -State Listen
```

Check Docker containers:

``` powershell
docker ps -a
```

If the existing `floci-aws` container is already running, do not start
another instance.

Use:

``` powershell
docker compose ps
```

## Issue 2: Docker is not running

Check:

``` powershell
docker info
```

Start Docker Desktop and wait until Docker Engine is ready.

## Issue 3: AWS CLI cannot connect

Check:

``` powershell
docker logs floci-aws --tail 50
```

Check the endpoint:

``` powershell
Test-NetConnection localhost -Port 4566
```

Verify environment variables:

``` powershell
$env:AWS_ENDPOINT_URL
$env:AWS_ACCESS_KEY_ID
$env:AWS_DEFAULT_REGION
```

## Issue 4: Azure CLI cannot connect

Check:

``` powershell
docker logs floci-azure --tail 50
```

Check port connectivity:

``` powershell
Test-NetConnection localhost -Port 4577
```

Verify the connection string:

``` powershell
$env:AZURE_STORAGE_CONNECTION_STRING
```

## Issue 5: Azure HTTPS certificate is not trusted

Download the Floci AZ certificate and import it into the Windows
current-user root store as described in Step 6.1.

For Terraform, make sure the current PowerShell session has the correct
certificate path:

``` powershell
$env:SSL_CERT_FILE = "E:\terraform\floci-az.crt"
```

Test the HTTPS endpoint:

``` powershell
Invoke-RestMethod `
  "https://localhost:4577/metadata/endpoints?api-version=2022-09-01"
```

If Terraform reports `x509: certificate signed by unknown authority`,
verify that the certificate file exists and that `SSL_CERT_FILE` points
to that exact file.

------------------------------------------------------------------------

# Step 9: Next Steps -- Cloud Automation Labs

After completing the basic setup, you can use Floci to practise the
following:

  AWS               Azure
  ----------------- ------------------------------------------------
  S3                Blob Storage
  DynamoDB          Azure Cosmos DB
  SQS               Queue Storage
  SNS               Event Grid
  Lambda            Azure Functions
  IAM               Supported identity and authorization emulation
  Secrets Manager   Key Vault
  CloudFormation    Azure Resource Manager

You can also explore:

-   Terraform automation.
-   Python automation using boto3.
-   Azure automation using Python SDK.
-   PowerShell automation.
-   GitHub Actions CI/CD pipelines.
-   Multi-cloud infrastructure provisioning.

**Important:** Floci is a local cloud emulator. Not every AWS or Azure
service or feature is necessarily implemented. Check service
compatibility before using a particular service in a lab. Emulator
testing does not replace testing against real cloud environments.

------------------------------------------------------------------------

## Useful References

-   [Floci Official Website](https://floci.io/)
-   [Floci CLI GitHub](https://github.com/floci-io/floci-cli)
-   [Floci AWS GitHub](https://github.com/floci-io/floci)
-   [Floci Azure GitHub](https://github.com/floci-io/floci-az)
-   [Docker Desktop](https://www.docker.com/products/docker-desktop/)
-   [AWS CLI
    Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
-   [Azure CLI
    Documentation](https://learn.microsoft.com/en-us/cli/azure/)
-   [Terraform
    Documentation](https://developer.hashicorp.com/terraform/docs)

------------------------------------------------------------------------

**Author:** Cloud & DevOps Lab

**Purpose:** Learning and experimenting with AWS and Azure services
locally using Docker Desktop, WSL 2 and Floci.
