Welcome to the Terraform-on-AWS wiki!

In Terraform, the resource blocks should be declared at the root level, outside the terraform block, which is typically used for configuration of the backend or other meta information.

Reinitialize Terraform:
Run the following commands to clean up and reinitialize Terraform:

terraform init -reconfigure


Check your Terraform Version:
Ensure you're using a valid Terraform version. Sometimes an old or misconfigured installation could cause issues:

terraform version
