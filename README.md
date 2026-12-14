# Two-Tier AWS VPC with NAT Gateway and Bastion Host

## Project Summary

This project deploys a two tier network on AWS that separates internet facing resources from private workloads.

The VPC `(10.0.0.0/16)` is split into a public subnet and a private subnet, and each has its own route table.

- Public route table: sends all internet-bound traffic `(0.0.0.0/0)` to the Internet Gateway, so instances in the public subnet can both send and receive internet traffic.
- Private route table: sends all internet-bound traffic (0.0.0.0/0) to the NAT Gateway in the public subnet. The NAT Gateway forwards it out through the Internet Gateway and returns only the replies, so private instances can make outbound connections while all inbound connections from the internet are blocked.

Both route tables also have the default local route `(10.0.0.0/16)`, which lets the two subnets reach each other inside the VPC. This is how the public instance can SSH into the private one.

The public EC2 instance accepts SSH and HTTP only from my own public IP address (a `/32` rule), so no other address on the internet can connect to it. The private EC2 instance has no public IP and accepts SSH only from the public instances security group, so the public instance acts as a bastion host.

The public and private EC2 instances each use a separate key pair. I used SSH agent forwarding so the private instances key stays on my laptop and is never copied onto the internet-facing public instance.

## What I Built

I built a two tier AWS network that follows the principle of least privilege. I kept public facing resources isolated from private workloads, and I separated outbound internet access from inbound reachability.

### Network architecture

<img width="2800" height="2020" alt="vpc-architecture" src="https://github.com/user-attachments/assets/e05af9f0-21b1-4cb9-9bef-21fea1ece33e" />

<br>

<br>

- I created a VPC (`10.0.0.0/16`) and split it into a public subnet and a private subnet.
- I attached an Internet Gateway to give the public subnet inbound and outbound internet access.
- I deployed a NAT Gateway, backed by an Elastic IP, in the public subnet so the private subnet has outbound-only internet access.

### Routing
- I set the public route table's default route (`0.0.0.0/0`) to the Internet Gateway.
- I set the private route table's default route (`0.0.0.0/0`) to the NAT Gateway, so the private subnet has no direct path from the internet.

### Compute
- I launched a public EC2 instance with a public IPv4 address, which I also used as the bastion host.
- I launched a private EC2 instance with no public IP, so it's reachable only from inside the VPC.

### Security controls
- I restricted the public EC2's security group to allow SSH and HTTP only from my own public IP (`/32`).
- I restricted the private EC2's security group to allow SSH only from the public EC2's security group, using a security group reference instead of a CIDR range.
- I gave each instance its own key pair and used SSH agent forwarding, so no private key is stored on the internet-facing instance.

### Validation
- I confirmed bastion access by connecting from the public instance to the private instance over SSH.
- I confirmed outbound access through the NAT Gateway by sending an HTTPS request (`curl -I https://google.com`) from the private instance.

### Future improvements
- Enable CloudWatch monitoring and alarms on both EC2 instances.
- Replace SSH bastion access with AWS Systems Manager Session Manager, so no inbound SSH ports are needed.
- Rebuild the whole setup as code with Terraform.

## Step 1: Create the VPC
- In the AWS console, I went to VPC and clicked Create VPC
- I named it `vpc-project` and gave it the IPv4 CIDR block `10.0.0.0/16`

<img width="1920" height="921" alt="image" src="https://github.com/user-attachments/assets/80b3a655-510f-4376-8545-26e56c6b3b85" />

<img width="1920" height="920" alt="image" src="https://github.com/user-attachments/assets/d85cf91c-779e-4cf3-a9f3-07857b167b70" />

## Step 2: Create the public and private subnets
- I created a public subnet and a private subnet inside `vpc-project`
- I created `PublicSubnet` with the CIDR `10.0.0.0/24` (256 IPs) and `Private Subnet` with `10.0.16.0/20` (4,096 IPs), both inside the VPC's `10.0.0.0/16` range
- I placed both subnets in the same Availability Zone (`eu-north-1a`)

<img width="958" height="926" alt="image" src="https://github.com/user-attachments/assets/adaa73f1-e9f1-4f7f-9ee6-0fae434c84ad" />

<img width="957" height="692" alt="image" src="https://github.com/user-attachments/assets/68356085-12be-45fe-9ec5-92086f0edeb9" />

<img width="1920" height="324" alt="image" src="https://github.com/user-attachments/assets/0d814230-491e-421e-9f43-e1291896a8d4" />

## Step 3: Create and attach an Internet Gateway
- I created an Internet Gateway named `<vpc-project-igw>`. A new Internet Gateway starts in the Detached state, because it isn't linked to any VPC yet
- I selected Actions → Attach to VPC and chose `vpc-project`
- The state changed to Attached, so the VPC now has a path to the internet

<img width="937" height="401" alt="image" src="https://github.com/user-attachments/assets/a75475b7-b1cc-4c55-ac8f-5b6edb6af6f9" />

<img width="957" height="376" alt="image" src="https://github.com/user-attachments/assets/07c0c09c-36db-4653-ba3d-21e5b420754e" />

<img width="939" height="402" alt="image" src="https://github.com/user-attachments/assets/75b10b1f-4126-4e64-9d85-a915aa06e98b" />

## Step 4: Allocate an Elastic IP
- Under Elastic IPs, I allocated a new Elastic IP address for the NAT Gateway to use

<img width="958" height="723" alt="image" src="https://github.com/user-attachments/assets/1d6b3bf4-6d4b-4a54-b62f-d52a7dae3ef4" />

<img width="1920" height="621" alt="image" src="https://github.com/user-attachments/assets/b82b4058-883a-43c4-9a09-6bf3e101a9ff" />

## Step 5: Create the NAT Gateway
- I created a NAT Gateway named `natgw-public-subnet` in `PublicSubnet`, with Zonal availability mode and Public connectivity type
- I assigned it the Elastic IP I allocated in the previous step
- Once its state showed Available, the NAT Gateway was ready to give the private subnet outbound internet access

<img width="959" height="967" alt="image" src="https://github.com/user-attachments/assets/f00a572d-f914-4e31-aa83-a200061bc4f4" />

<img width="1920" height="566" alt="image" src="https://github.com/user-attachments/assets/4376c52f-0a4c-4073-ada5-b18c7a732cf6" />

## Step 6: Configure the route tables
- I created `PublicRouteTable` in `vpc-project`, added a route sending `0.0.0.0/0` to the Internet Gateway (`vpc-project-igw`), and associated it with `PublicSubnet`
- I created `PrivateRouteTable`, added a route sending `0.0.0.0/0` to the NAT Gateway (`natgw-public-subnet`), and associated it with `PrivateSubnet`
- I kept the default `local` route (`10.0.0.0/16`) in both tables, which lets my two subnets communicate inside the VPC

<img width="1913" height="541" alt="image" src="https://github.com/user-attachments/assets/b95e6c84-190b-4792-b26c-a0f9c34bbdc4" />

<img width="1920" height="539" alt="image" src="https://github.com/user-attachments/assets/286714c9-fcec-4fa3-b27a-80cb1bc06c12" />

## Step 7: Launch the public EC2 instance
- I went to EC2 and clicked Launch Instance
- I named it `ec2-vpc-project-public`, chose Amazon Linux 2023, and created the key pair `ec2-vpc-project-public`
- I placed it in `vpc-project` and the public subnet, with Auto-assign public IP enabled
- I created the security group `ssh-http-sg`, which allows SSH (22) and HTTP (80) only from my IP (`/32`)

<img width="816" height="505" alt="image" src="https://github.com/user-attachments/assets/552c04c9-8263-4381-8354-d1279a38c9f4" />

<img width="1920" height="534" alt="image" src="https://github.com/user-attachments/assets/41df2018-cb76-4b48-9e9e-b42642c0a908" />











