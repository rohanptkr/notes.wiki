1] What is terraform?
Terraform is an Infrastructure as Code (IaC), that lets you define, provision, update, and destroy infrastructure using human‑readable configuration files instead of doing manual setup in cloud consoles.

2] Terraform Lifecycle
init → plan → apply → destroy
init : Initializes the configuration and downloads the necessary providers and plugins.
plan : This will allow you to preview the changes, that terraform will make to your infrastructure.
apply : Applies the changes.
destroy : Destroy the infrastructure, It removes all the resources defined in the configuration.

3] Terraform Statefile
Terraform state file is like taking the snapshot of your infrastructure, this file contains the detailed information about the resources.
When you run terraform apply, the state file is automatically generated and updated. It is stored locally named terraform.tfstate.

4] Local state vs Remote state
local state : Terraform stores the state file on your local machine.
Remote state : State is stored in a shared remote backend.

Remote Backends -
AWS S3 (+ DynamoDB locking)
Azure Blob Storage
Google Cloud Storage

5] What is providers ?
Terraform providers are plugins that allow Terraform to interact with cloud platforms.

Syntax-
provider "aws" {
  region = "us-east-1"
}

6] Terraform import
Terraform command imports existing resources into terraforms state. It allows you to manage resources that were created by other tools, eg:cloudformation
Syntax - terraform import <resource Address> <Resource IP>

7] Terraform Drift
Terraform drift is when the state of your infrastructure differs from what's defined in your terraform configuration files. It happens mostly because of manual changes.

8] Terraform state locking
State locking is a mechanism in Terraform that prevents multiple users or processes from modifying the same state file at the same time.
State locking ensures that only ONE Terraform operation can update the state file at a time.

9] Terraform provisioners
Provisioners help configure something after a resource is created.
