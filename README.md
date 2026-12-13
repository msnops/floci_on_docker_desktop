# floci_on_docker_desktop
Guide to install Floci on Docker desktop with WSL

# Pre-Requisites
. WSL
. Docker Desktop
. GIT CLI
. AWS CLI
. Azure CLI
. Floci CLI
## Step1:
Install WSL 
open `cmd` as administrator
run `wsl --install`

Install GIT
Follow below page to install GIT on windows CLI
https://git-scm.com/install/windows?

Install AWS CLI
Follow below page to install AWS CLI on windows
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Install Azure CLI
https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest&pivots=winget#winget-windows-package-manager
winget install --exact --id Microsoft.AzureCLI

Install Floci CLI
irm https://floci.io/install.ps1 | iex

reboot the PC
## Step 2
Download Docker Desktop
https://www.docker.com/products/docker-desktop/
Install the downloaded exe file and choose `WSL` as installation place. WSL works great with Docker container than normal desktop

Once installed, it will ask for Docker login, if you dont have an account, create a new one with google, else login directly

## Step3:
Open Docker Desktop
at the bottom of the page, on the right side corner, click on `>_ Terminal` --> click on Enable

Run below commands to verify docker
docker --version
docker compose version


## Step4:
Check of Git command by just typing `git` in the above opened terminal
If not available download it from https://git-scm.com/install/windows? and install it.

## Step5:
Create Floci folder on the target drive e.g. `C:` or `E:`
mkdir E:\Floci
cd E:\Floci
mkdir aws-data
mkdir azure-data

create and open compose.yaml file in notepad and copy the below content
notepad compose.yaml 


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
    ports:
      - "4577:4577"
    volumes:
      - ./azure-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped


Pull the latest floci AWS/Azure Images using below command
docker compose pull

Start both AWS and Azure containers
docker compose up -d

Check the container status 
docker ps

open below URL's in Chrome to get AWS and Azure floci dash boards
AWS UI runs on port 4500
Azure UI runs on port 4502

Azure: http://localhost:4577/_floci/ui
AWS: http://localhost:4566/_floci/ui

## Step6:
How to communicate with AWS via CLI or Terraform




