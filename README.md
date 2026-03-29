Create a VPC with Subnets in Different Availability Zones

1. Create a VPC
Go to the VPC Dashboard
Click Create VPC
Select VPC only
Enter:
Name: MyVPC
IPv4 CIDR block: 10.0.0.0/16
Click Create VPC

2. Create Subnets
Go to Subnets → Create subnet
Select your VPC (MyVPC)
Create two subnets:

Public Subnet

Name: Public-Subnet-A
Availability Zone: e.g. us-east-1a
CIDR: 10.0.1.0/24

Private Subnet

Name: Private-Subnet-B
Availability Zone: e.g. us-east-1b
CIDR: 10.0.2.0/24

3. Create Internet Gateway (IGW)
Go to Internet Gateways
Click Create IGW
Attach it to MyVPC

4. Configure Route Table for Public Subnet
Go to Route Tables
Create a route table → attach to MyVPC
Add route:
Destination: 0.0.0.0/0
Target: Internet Gateway
Associate with Public Subnet


Set Up and Test a NAT Gateway

1. Create NAT Gateway
Go to NAT Gateways
Click Create NAT Gateway
Choose:
Public Subnet (Public-Subnet-A)
Allocate Elastic IP
Click Create

2. Configure Private Route Table
Create a new Route Table
Add route:
Destination: 0.0.0.0/0
Target: NAT Gateway
Associate with Private Subnet

3. Launch EC2 Instances for Testing

Use Amazon EC2

Launch:
1 instance in Public Subnet
1 instance in Private Subnet

4. Test NAT Gateway
SSH into Public EC2
From there, SSH into Private EC2
On Private EC2, run


3. Implement Security Group and NACL

A. Security Group (Instance-Level Firewall)
1 Create Security Group
Go to Security Groups
Click Create Security Group
Configure:

Inbound Rules

SSH (port 22) → Your IP
HTTP (port 80) → Anywhere (optional)

Outbound Rules

Allow all traffic (default)

2: Attach to EC2
Assign security group when launching EC2
OR
Edit existing instance → attach security group

B. Network Access Control List (NACL)
Step 1: Create NACL
Go to Network ACLs
Click Create NACL
Associate with your VPC

Inbound Rules
| Rule # | Protocol | Port | Source    | Allow/Deny |
| ------ | -------- | ---- | --------- | ---------- |
| 100    | TCP      | 22   | Your IP   | ALLOW      |
| 110    | TCP      | 80   | 0.0.0.0/0 | ALLOW      |
| *      | ALL      | ALL  | 0.0.0.0/0 | DENY       |

Outbound Rules
| Rule # | Protocol | Port | Destination | Allow/Deny |
| ------ | -------- | ---- | ----------- | ---------- |
| 100    | ALL      | ALL  | 0.0.0.0/0   | ALLOW      |

3. Associate NACL with Subnet
Attach NACL to:
Public subnet
Private subnet (optional different rules)