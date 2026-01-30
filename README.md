# Terraform-Multiple_Providers
### Deploying Resources in Multiple AWS Regions Using Multiple Providers and Data Sources
This example demonstrates how to use multiple AWS provider configurations in Terraform to deploy resources in two different regions.
Each region uses a different AWS CLI profile and its own provider alias.

In addition, we use Terraform data sources to dynamically look up the latest Amazon Machine Image (AMI) instead of hardcoding IDs.

This pattern is useful for:

- Multi-region deployments

- Cross-account scenarios

- Disaster recovery testing

- Advanced Terraform learning labs

## Prerequisites

You must have at least two AWS CLI profiles configured locally.

To list your profiles:

aws configure list-profiles

<img width="346" height="53" alt="image" src="https://github.com/user-attachments/assets/d0b2b199-16a4-41a7-b446-70bec02afe3f" />


Example output:

Each profile can point to:

- The same AWS account (different permissions), or

- Completely different AWS accounts

 ## Terraform Configuration Overview

We define two AWS providers, each with:

- A different region

- A different profile

- A unique alias

provider "aws" {
  alias   = "east"
  region  = "us-east-1"
  profile = "default"
}

provider "aws" {
  alias   = "west"
  region  = "us-west-2"
  profile = "terraform-course"
}


This tells Terraform:

- Use provider aws.east for resources in us-east-1

- Use provider aws.west for resources in us-west-2
  


<img width="1092" height="369" alt="image" src="https://github.com/user-attachments/assets/b5c80b7b-43ec-4414-a8f8-c010d9cfdc72" />

## Using Data Sources to Select the Latest AMI

Instead of hardcoding an AMI ID, we dynamically query AWS for the latest Amazon Linux image in each region.

<img width="914" height="541" alt="image" src="https://github.com/user-attachments/assets/85f19ac3-9601-4bfd-9f6a-f4ecdbabab4e" />


<img width="999" height="592" alt="image" src="https://github.com/user-attachments/assets/c75b512b-1719-4d23-8e1f-5a788efa9f35" />

## These data sources return the correct AMI for each region automatically.
- Initialize and Apply

## Run the standard Terraform workflow:

-  terraform init
-  terraform plan
-  terraform apply


Terraform will create:

- One EC2 instance in us-east-1

- One EC2 instance in us-west-2

The AMIs are selected dynamically based on the filters defined in the data sources.

## Result

After applying the configuration, you will see:

- An instance running in us-east-1

- Another instance running in us-west-2

Each instance was:

- Created using a different AWS CLI profile

- Launched with the latest Amazon Linux AMI available in its region

Key Takeaways

- Terraform supports multiple providers with aliases

- Each resource explicitly selects which provider to use

- Data sources allow dynamic lookups instead of hardcoded values

- This pattern enables multi-region and multi-account deployments



