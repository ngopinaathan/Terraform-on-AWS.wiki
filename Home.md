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

1. string - mentioned in ""

2. list - a sequence of values of the same type. list has to be in square brackets []. list(string) which means list of string values. ["10.0.1.0/24","10.0.2.0/24"]

3. list of objects - they are used to store data values in key value pairs within curly brackets {}. [] brackets are used for list of objects. No keys are associated with list of objects. Provide the values directly without Keys
<img width="808" height="633" alt="image" src="https://github.com/user-attachments/assets/6a9620d4-7a78-48f9-b25a-f2e584583e0e" />![alt](url)

4. map of objects - a lookup table, matching keys to values, all of the same type. {} brackets are used for map of objects. Keys are present corresponding values are objects
<img width="1038" height="692" alt="image" src="https://github.com/user-attachments/assets/dbc7b109-a112-4e0f-ab15-4a33b1681edf" />


<img width="1607" height="87" alt="image" src="https://github.com/user-attachments/assets/0735758c-47e5-415d-aa1d-fe5424443bf2" />

5. set - an unordered collection of unique values, all of the same type

----------------------------------------------------------

Meta argument - 

is not resource specific. it can be used with any resources and can be used even with modules
count is a meta-argument defined by Terraform language
meaning - in the resource block instead of just defining 1 resource type you can declare any resources without writing a separete block for each one
if a resource or module block includes a count argument who value is a whole number, Terraform will create that many instances

count has an attribute called index which count.index. Distinct index number (starting with 0)

-----------------------------------------

implicit dependencies - done using .id which is an attribute. output. create the vpc first then create a the subnet using the vpc id i.e.., aws_vpc.id. This is used for the order of resource creation as terraform script creates resource in parallel

explicit dependencies - done using the keyword depends_on. create the s3 bucket first then create the ec2. depends_on will be mentioned in the ec2 resource block by mentioning the s3 resource block name

-------------------------------------------------

Dynamic Block

<img width="1190" height="78" alt="image" src="https://github.com/user-attachments/assets/88573868-d84c-4898-abf5-e1b5c9d72aac" />


<img width="1312" height="702" alt="image" src="https://github.com/user-attachments/assets/ede3db20-26bf-4561-8ed0-d28441917469" />

------------------------------------------------------
Data Source : 

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/eip

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eip_association

Elastic IPs cannot be created via Terraform. So it needs to be created from AWS Console but can be ready from the terraform. Elastic static ips are Static Public IPs

-------------------------------------------------------

Output Values - Terraform outputs values let you export data about your resource  

terraform output - is the cmd line to get the output values

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc#attribute-reference

-------------------------------------------------------------------------------

Condition Expresson

condition ? true_val : false : val


