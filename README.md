# Two-Tier AWS VPC with NAT Gateway and Bastion Host

Custom AWS VPC with public and private subnets, a NAT Gateway for outbound-only internet access, and bastion host SSH access to the private instance.

## Project Overview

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

<img width="2800" height="2020" alt="VPC Architecture" src="https://github.com/user-attachments/assets/8bad0be7-9354-48e2-aafe-59a0a5f6e9bb" />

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

### Stretch goals
- I used the public EC2 as a bastion host to reach the private instance ✅

### Future improvements
- Enable CloudWatch monitoring and alarms on both EC2 instances.
- Replace SSH bastion access with AWS Systems Manager Session Manager, so no inbound SSH ports are needed.
- Rebuild the whole setup as code with Terraform.

