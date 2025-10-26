Welcome to the Terraform-on-AWS wiki!

In Terraform, the resource blocks should be declared at the root level, outside the terraform block, which is typically used for configuration of the backend or other meta information.
------------------------------------------------------------
Reinitialize Terraform:
Run the following commands to clean up and reinitialize Terraform:

terraform init -reconfigure

-------------------------------------------------------------
Check your Terraform Version:
Ensure you're using a valid Terraform version. Sometimes an old or misconfigured installation could cause issues:

terraform version

-------------------------------------------------------------

terraform apply -var "instance_name=YetAnotherName"     - overriding input variables at runtime. instance_name is the variable name

--------------------------------------------------

variable types 👍 

1. string
2. list - a sequence of values of the same type. list has to be in square brackets []. list(string) which means list of string values. ["10.0.1.0/24","10.0.2.0/24"]
3. object - they are used to store data values in key value pairs within curly brackets {}
<img width="808" height="633" alt="image" src="https://github.com/user-attachments/assets/6a9620d4-7a78-48f9-b25a-f2e584583e0e" />![alt](url)

4. map of objects - a lookup table, matching keys to values, all of the same type
5. set - an unordered collection of unique values, all of the same type

----------------------------------------------------------

Meta argument - 

is not resource specific. it can be used with any resources and can be used even with modules
count is a meta-argument defined by Terraform language
meaning - in the resource block instead of just defining 1 resource type you can declare any resources without writing a separete block for each one
if a resource or module block includes a count argument who value is a whole number, Terraform will create that many instances

count has an attribute called index which count.index. Distinct index number (starting with 0)