# Two-Tier AWS VPC with NAT Gateway and Bastion Host

Custom AWS VPC with public and private subnets, a NAT Gateway for outbound-only internet access, and bastion host SSH access to the private instance.

## Project Overview

This project deploys a two-tier network on AWS that separates internet-facing resources from private workloads.

The VPC `(10.0.0.0/16)` is split into a public subnet and a private subnet, and each has its own route table.

- Public route table: sends all internet-bound traffic `(0.0.0.0/0)` to the Internet Gateway, so instances in the public subnet can both send and receive internet traffic.
- Private route table: sends all internet-bound traffic (0.0.0.0/0) to the NAT Gateway in the public subnet. The NAT Gateway forwards it out through the Internet Gateway and returns only the replies, so private instances can make outbound connections while all inbound connections from the internet are blocked.

Both route tables also have the default local route `(10.0.0.0/16)`, which lets the two subnets reach each other inside the VPC. This is how the public instance can SSH into the private one.

The public EC2 instance accepts SSH and HTTP only from my own public IP address (a `/32` rule), so no other address on the internet can connect to it. The private EC2 instance has no public IP and accepts SSH only from the public instances security group, so the public instance acts as a bastion host.

The public and private EC2 instances each use a separate key pair. I used SSH agent forwarding so the private instance's key stays on my laptop and is never copied onto the internet-facing public instance.
