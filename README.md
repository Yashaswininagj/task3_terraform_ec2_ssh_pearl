📌 **Objective**

The goal of Day 3 was to:
Learn AWS core concepts
Launch an EC2 instance manually and using Terraform
Generate and manage SSH keys using Terraform
Configure security groups
Connect to the EC2 instance via SSH
Manage infrastructure using Terraform lifecycle commands
Push the complete setup to GitHub

**🧠 AWS Core Concepts Learned**

EC2 (Elastic Compute Cloud): Virtual servers in AWS used to run applications.
AMI (Amazon Machine Image): Template used to create EC2 instances.
Instance type: Defines CPU, memory, and networking capacity (used t3.micro).
VPC (Virtual Private Cloud): A logically isolated network in AWS.
Security Group: Acts as a virtual firewall controlling inbound and outbound traffic.
Key Pair: Used for secure SSH access to EC2 instances.

**🛠 Tools & Technologies Used**

AWS EC2
Terraform
VS Code
Git & GitHub
Git Bash / PowerShell

📁 Project Folder Structure
terraform_tuto/
│── ec2.tf
│── provider.tf
│── README.md
│── .gitignore
│── .terraform.lock.hcl


**Terraform state files and private keys were excluded using .gitignore.**
**Step 1: AWS Provider Configuration**

Configured the AWS provider to allow Terraform to communicate with AWS.

provider "aws" {
  region = "us-west-2"
}

**Step 2: SSH Key Generation Using Terraform******

Generated an SSH key pair using Terraform instead of creating it manually.

Private Key Generation
resource "tls_private_key" "rsa" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

Register Public Key in AWS
resource "aws_key_pair" "TF_Key" {
  key_name   = "TF_Key"
  public_key = tls_private_key.rsa.public_key_openssh
}

Store Private Key Locally
resource "local_file" "TF_Key" {
  content  = tls_private_key.rsa.private_key_pem
  filename = "tfkey.pem"
}

 **Step 3: Security Group Configuration**

Created a security group using Terraform to allow required traffic.
Inbound Rules
SSH (22)
HTTP (80)
HTTPS (443)

resource "aws_security_group" "TF_SG" {
  name        = "tf-sg"
  vpc_id      = "<VPC_ID>"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

**Step 4: EC2 Instance Creation Using Terraform**

Provisioned an EC2 instance and attached:
Security Group
SSH Key Pair

resource "aws_instance" "example" {
  ami                    = "ami-055a9df0c8c9f681c"
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.TF_SG.id]
  key_name               = aws_key_pair.TF_Key.key_name

  tags = {
    Name = "Terraform_Ec2"
  }
}

**Step 5: Terraform Commands Used**
terraform init
terraform validate
terraform plan
terraform apply -auto-approve

**To delete resources:**
terraform destroy -auto-approve

**Step 6: SSH into EC2 Instance**

After the EC2 instance was created, connected to it using SSH.
chmod 400 tfkey.pem
ssh -i tfkey.pem ec2-user@<PUBLIC_IP>

Successfully logged into the EC2 instance.

**Step 7: Cleanup and Best Practices**
Deleted EC2 instances when not in use using terraform destroy
Used .gitignore to prevent pushing sensitive files:
terraform.tfstate
.terraform/
*.pem

📌 **GitHub Repository**

The complete Terraform configuration and documentation were pushed to GitHub as part of the submission.
✅ Outcome
Successfully provisioned EC2 using Terraform
Automated SSH key generation and management
Gained hands-on experience with Terraform workflow
Understood infrastructure lifecycle management
Practiced GitHub version control and documentation

🎯 **Conclusion**
Day 3 provided practical experience in Infrastructure as Code (IaC) using Terraform. The task helped in understanding how cloud infrastructure can be automated, secured, and managed efficiently.
