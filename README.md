# Two-Tier AWS VPC with NAT Gateway and Bastion Host

## Project Summary

In this project, I designed and deployed a two-tier network on AWS that separates internet-facing resources from private workloads. I built a custom VPC with a public and a private subnet, gave the private subnet outbound-only internet access through a NAT Gateway, and secured access with tightly scoped security groups and a bastion host. I documented every stage below, from creating the VPC to testing connectivity.

## Architecture

<img width="2800" height="2020" alt="vpc-architecture" src="https://github.com/user-attachments/assets/e05af9f0-21b1-4cb9-9bef-21fea1ece33e" />

## What I Built
### Network 

- I created a VPC (`10.0.0.0/16`) and split it into a public subnet and a private subnet.
- I attached an Internet Gateway to give the public subnet inbound and outbound internet access.
- I deployed a NAT Gateway, backed by an Elastic IP, in the public subnet so the private subnet has outbound-only internet access.

### Routing
- **Public route table:** I routed `0.0.0.0/0` to the Internet Gateway, so my public EC2 can send and receive internet traffic.
- **Private route table:** I routed `0.0.0.0/0` to the NAT Gateway, so my private EC2 can reach the internet without being reachable from it.
- **Local route:** I kept the default `10.0.0.0/16` route in both, so my public EC2 can reach the private one over SSH.
  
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

<img width="1914" height="359" alt="image" src="https://github.com/user-attachments/assets/6a3d22cb-beab-4ba7-a3ad-8fcbf95af38c" />

## Step 3: Create and attach an Internet Gateway
- I created the Internet Gateway `vpc-project-igw`, which started in the Detached state because it wasn't linked to any VPC yet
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
- Both tables include the default `local` route (`10.0.0.0/16`), which AWS adds automatically. It lets my two subnets route traffic to each other inside the VPC, while my security groups control which traffic is actually allowed.

<img width="1913" height="541" alt="image" src="https://github.com/user-attachments/assets/b95e6c84-190b-4792-b26c-a0f9c34bbdc4" />

<img width="1920" height="539" alt="image" src="https://github.com/user-attachments/assets/286714c9-fcec-4fa3-b27a-80cb1bc06c12" />

## Step 7: Launch the public EC2 instance
- I went to EC2 and clicked Launch Instance
- I named it `ec2-vpc-project-public`, chose Amazon Linux 2023, and created the key pair `ec2-vpc-project-public`
- I placed it in `vpc-project` and the public subnet, with Auto-assign public IP enabled
- I created the security group `ssh-http-sg`, which allows SSH (22) and HTTP (80) only from my IP (`/32`)

<img width="816" height="505" alt="image" src="https://github.com/user-attachments/assets/552c04c9-8263-4381-8354-d1279a38c9f4" />

<img width="1920" height="534" alt="image" src="https://github.com/user-attachments/assets/41df2018-cb76-4b48-9e9e-b42642c0a908" />

## Step 8: Launch the private EC2 instance
- I launched a second instance named `ec2-vpc-project-private` on Amazon Linux 2023, with its own key pair `ec2-vpc-project-private`
- I placed it in `vpc-project` and `PrivateSubnet`, with Auto-assign public IP disabled, so it can't be reached directly from the internet
- I created the security group `private-ec2-sg` with one inbound rule: SSH (22) allowed only from `ssh-http-sg`, the public EC2's security group
- I used a security group reference instead of an IP range, so only instances in `ssh-http-sg` can connect, even if their IPs change

<img width="945" height="966" alt="image" src="https://github.com/user-attachments/assets/33e98ed0-ffa6-4eb5-951f-1be0f2874278" />

## Step 9: SSH into the private EC2 through the bastion host
- From my laptop, I started ssh-agent, loaded the private key, and connected to the public EC2 with agent forwarding (`ssh -A`)
- From the public EC2, I connected to the private EC2 over SSH using its private IP

<img width="1000" height="943" alt="image" src="https://github.com/user-attachments/assets/dfd7a248-c01b-4d0f-8313-d3b3a5b8f8f6" />

### Accessing the private EC2 using SSH agent forwarding

My private EC2 has no public IP, so it can't be reached from the internet. To connect to it, I used the public EC2 as a bastion host. Each instance has its own key pair, and I didn't want to copy the private instance's key onto the internet-facing public instance. To avoid that, I used SSH agent forwarding.

From my laptop, I ran:

    eval $(ssh-agent)
    ssh-add ec2-vpc-project-private.pem
    ssh-add -l
    ssh -A -i ec2-vpc-project-public.pem ec2-user@<public-IP>

- `eval $(ssh-agent)` started the SSH agent on my laptop (`Agent pid 137064`). The agent holds my keys in memory, and without it, `ssh-add` has nowhere to load the key.
- `ssh-add` loaded the private instance's key into the agent (`Identity added: ec2-vpc-project-private.pem`).
- `ssh-add -l` confirmed the key was loaded by listing its RSA fingerprint.
- `ssh -A` logged me into the public EC2 (`ip-10-0-0-46`) with the public instance's key. The `-A` flag turns on agent forwarding, so the public EC2 can use the keys held on my laptop without storing them.

From the public EC2, I then ran:

    ssh ec2-user@<private-IP>

I didn't use a key file in this command. The public EC2 used the forwarded agent to authenticate with the private key on my laptop, and my prompt changed to `ec2-user@ip-10-0-22-245`, which confirmed I was on the private instance.

The private key was never copied onto the public EC2. If the public instance were ever compromised, there would be no key file stored on it for an attacker to steal.

## Step 10: Test outbound internet access through the NAT Gateway
- On the private EC2, I ran `curl -I https://google.com` and received an `HTTP/2 301` response
- The private instance has no public IP, so the request could only have reached the internet through the NAT Gateway. This confirmed outbound access works while the instance stays unreachable from the internet

<img width="1919" height="445" alt="image" src="https://github.com/user-attachments/assets/6a9f7d07-d56e-4689-a351-bd7edb4c0d0e" />

## Design Decisions
- **Security group referencing over CIDR rules:** I allowed SSH into the private EC2 from the bastion's security group rather than its IP address. AWS matches the rule against any instance with that security group attached, so access keeps working even if the bastion is replaced or its IP changes.
- **Agent forwarding over key copying:** I never copied the private instance's `.pem` key onto the bastion, so the key can't be stolen from it. Agent forwarding still exposes my agent while a session is open, so for production I'd use `ssh -J` (ProxyJump) or Session Manager instead.
- **Outbound access only for the private tier:** I routed the private subnet through a NAT Gateway, so the private EC2 can pull updates without ever being reachable from the internet.
- **Single AZ NAT Gateway:** I deployed one zonal NAT Gateway to keep costs down for this build. In production, I'd deploy one per Availability Zone for resilience.
- **Cost awareness:** After validating the setup, I deleted the NAT Gateway, released the Elastic IP and terminated both EC2 instances. The NAT Gateway, public IPv4 addresses, running instances and their EBS volumes all bill whether or not they're in use.

## Future Improvements
- I'd enable CloudWatch monitoring and alarms on both EC2 instances
- I'd replace SSH bastion access with AWS Systems Manager Session Manager, removing the need for any inbound SSH ports
- I'd define the entire setup as code with Terraform, so it's repeatable and version-controlled






