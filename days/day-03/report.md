# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh

ClaimDesk's infrastructure can be rebuilt from Terraform configuration without manually setting up a server.
I rebuilt the infrastructure from a fresh copy of the repository, with Terraform taking 1 minute 43.501 seconds.
The security group, which acts as a firewall, is configured to allow HTTP access only from my laptop's public IP address.
Terraform can detect manual changes when a plan is run and restore the intended configuration when applied.
The infrastructure can be recreated, but its resource identifiers and previously stored data are not automatically restored.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy.` (Reconstructed from the exercise; original terminal output not retained.)
- **Why it matters to Meridian:** A private S3 bucket provides storage for claim documents independently of the application server. Documents can survive server replacement if the bucket is retained.

### Job B: somebody left the door open

- **What `terraform plan` showed me:** The expected correction was to remove the unrestricted HTTP access rule (`0.0.0.0/0`). The reconstructed plan is `Plan: 0 to add, 1 to change, 0 to destroy.` Original terminal output was not retained.
- **What I would ask before closing the door at a real client:** I would ask who made the change, why it was needed and whether restricting access would affect business operations. If customer data was exposed, I would restrict access promptly and notify the security team according to the incident procedure.

### Job C: the handover test

- **How long the rebuild took:** `real 1m43.501s` for Terraform execution, excluding application startup.
- **What came back, and what did not:** Terraform recreated the EC2 instance, security group and S3 bucket with new resource identifiers. Previous database records and document contents are not automatically recovered by infrastructure code. Application availability and the empty database response were not independently verified in the recorded results.

## 3. One risk I see

The database runs on the application server. Replacing that server could cause the loss of customer claims.

In Job D, I changed the application environment from `dev` to `demo` and checked the plan without applying it. The configuration could trigger EC2 replacement. I removed the change and ran the plan again. Terraform confirmed: `No changes. Your infrastructure matches the configuration.`

Before approving server replacement, I would check whether a recent database backup exists and whether it can be restored. I would recommend an independent database service such as Amazon RDS with automated backups.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I asked how we could know if someone manually changed the infrastructure. I learned that Terraform detects differences when a plan is run rather than continuously monitoring AWS. AWS Config and scheduled Terraform plans can help detect changes automatically.
- **One thing the AI told me that I checked in my own terminal, and what I found:** AI explained that removing the environment configuration change would prevent the proposed server replacement. I ran `terraform plan` after reverting the change and confirmed that there were no changes.

## 5. One problem I hit

Initially, when I executed `terraform state list`, I encountered an error stating that no state file was found. This happened because the infrastructure had not yet been deployed.

I resolved it by configuring the required variables, running `terraform init` and executing `terraform apply`. After successful deployment, I ran `terraform state list` again and verified that Terraform was tracking the infrastructure resources.

This helped me understand the importance of Terraform state in managing infrastructure.
