# Part 2: The network, and the servers

[Week 8](README.md) › Part 2 of 4

Build a private network on AWS, with a firewall for each server, then the two servers, and the secrets they need: all with Terraform.

---

## 7. A network of your own

**Official docs:** [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html), [Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html), [Internet gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)

**What it is:**
- *"With Amazon Virtual Private Cloud (Amazon VPC), you can launch AWS resources in a logically isolated virtual network that you've defined."*
- *"A subnet is a range of IP addresses in your VPC."*
- *"An internet gateway is a horizontally scaled, redundant, and highly available VPC component that allows communication between your VPC and the internet."*

**In plain words:** in week 4, Docker Compose gave your containers a private network, where they found each other by name. A **VPC** is the same idea on AWS: your own private network, that nobody else's servers are in. You choose its addresses:
- `10.0.0.0/16` means every address that starts with `10.0.`: about 65,000 of them. The `/16` says how many of the 32 bits of an address are fixed: here, the first 16, `10.0`.
- A **subnet** is a smaller range inside it, `10.0.1.0/24`: the 256 addresses that start with `10.0.1.`. Your servers get addresses from it.
- An **internet gateway** is the VPC's door to the internet. A **route table** says which traffic goes through it: `0.0.0.0/0`, meaning "any address that isn't in the VPC".

Start the branch:
```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git checkout main
git pull
git checkout -b add-network-and-servers
```
Create `infra/network.tf`:
<!-- test: write infra/network.tf -->
```hcl
resource "aws_vpc" "shop" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags = {
    Name = "shop"
  }
}

resource "aws_internet_gateway" "shop" {
  vpc_id = aws_vpc.shop.id
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.shop.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
  tags = {
    Name = "shop-public"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.shop.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.shop.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```
Resources refer to each other: `vpc_id = aws_vpc.shop.id` means "the ID of the VPC called `shop`, once it exists". Terraform works out the order from these references: the VPC first, then what is inside it.

The subnet is **public**: its servers get a public address, and can reach the internet, to download Docker images. That does not mean anyone can reach *them*. That is the firewall's job.

---

## 8. Firewalls: security groups

**Official docs:** [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

**What it is:** *"A security group controls the traffic that is allowed to reach and leave the resources that it is associated with."* ([AWS](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html))

**In plain words:** a firewall around each server. By default, nothing gets in. Each **rule** lets in one kind of traffic, on one port, from one place. Your shop needs exactly three:

| Who | Reaches | On port | Why |
|---|---|---|---|
| CloudFront, AWS's front door (Part 3) | the shop server | 80 | customers' browsers come in only through CloudFront |
| the payments server | the shop server | 8080 | payments fetches Keycloak's public keys, to check tokens |
| the shop server | the payments server | 8001 | orders calls payments |

Nothing else gets in: not SSH, not the database, not Grafana directly. A rule can name another security group as its source: "any server in the `shop` group". That stays right even when the server's address changes.

Add to `infra/network.tf`:
<!-- test: append infra/network.tf -->
```hcl

# Firewalls. Each server lets in only what it needs, from where it needs it.
resource "aws_security_group" "shop" {
  name        = "shop"
  description = "The shop server"
  vpc_id      = aws_vpc.shop.id
}

resource "aws_security_group" "payments" {
  name        = "payments"
  description = "The payments server"
  vpc_id      = aws_vpc.shop.id
}

data "aws_ec2_managed_prefix_list" "cloudfront" {
  name = "com.amazonaws.global.cloudfront.origin-facing"
}

resource "aws_vpc_security_group_ingress_rule" "shop_web_from_cloudfront" {
  security_group_id = aws_security_group.shop.id
  description       = "The website, only through CloudFront"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
  prefix_list_id    = data.aws_ec2_managed_prefix_list.cloudfront.id
}

resource "aws_vpc_security_group_ingress_rule" "shop_keys_from_payments" {
  security_group_id            = aws_security_group.shop.id
  description                  = "Keycloak public keys, for payments"
  ip_protocol                  = "tcp"
  from_port                    = 8080
  to_port                      = 8080
  referenced_security_group_id = aws_security_group.payments.id
}

resource "aws_vpc_security_group_ingress_rule" "payments_from_shop" {
  security_group_id            = aws_security_group.payments.id
  description                  = "Payments, only for orders on the shop server"
  ip_protocol                  = "tcp"
  from_port                    = 8001
  to_port                      = 8001
  referenced_security_group_id = aws_security_group.shop.id
}

resource "aws_vpc_security_group_egress_rule" "shop_out" {
  security_group_id = aws_security_group.shop.id
  description       = "Out to the internet: images, updates, AWS APIs"
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}

resource "aws_vpc_security_group_egress_rule" "payments_out" {
  security_group_id = aws_security_group.payments.id
  description       = "Out to the internet: images, updates, AWS APIs"
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}
```
- **Ingress** rules are for traffic coming in; **egress** rules for traffic going out. Out is open, so the servers can download images.
- A `data` block reads something that already exists, instead of creating it. AWS publishes the list of CloudFront's addresses as a **managed prefix list**, and keeps it up to date.

---

## 9. The servers

**Official docs:** [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

**What it is:** *"Amazon Elastic Compute Cloud (Amazon EC2) provides on-demand, scalable computing capacity in the Amazon Web Services (AWS) Cloud."* *"An IAM role is an IAM identity that you can create in your account that has specific permissions."* ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html))

**In plain words:** an EC2 **instance** is a virtual server, rented by the hour. Its **instance type** says how big it is:
- the shop server runs eight containers, including Keycloak, so it gets an `m7i-flex.large`: 2 CPUs and 8 GB of memory;
- the payments server runs one small container: a `t3.micro`, with 1 GB.

Both types are Free Tier eligible.

A server that needs to call AWS, for example to read a secret, needs permissions. It gets them the way week 7's Part 5 described: the server takes on an **IAM role**, and AWS gives it short-lived credentials, automatically. No key is stored on the server.

When each server starts for the first time, it runs a short setup script. Create `infra/server-setup.sh`:
<!-- test: write infra/server-setup.sh -->
```bash
#!/bin/bash
# Runs once, when the server is first started: installs Docker, and gets the shop's code.
set -euo pipefail
apt-get update -q
apt-get install -y -q docker.io docker-compose-v2 git
snap install aws-cli --classic
echo "${role}" > /etc/shop-role
echo "${region}" > /etc/shop-region
git clone https://github.com/${repository}.git /opt/shop
```
The servers run **Ubuntu Linux**, as almost all servers do. You never type these commands yourself: the server runs them. `${role}`, `${region}` and `${repository}` are filled in by Terraform.

Create `infra/servers.tf`:
<!-- test: write infra/servers.tf -->
```hcl
# Ubuntu 24.04, the latest image, as published by Canonical
data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

# What the servers themselves may do: be managed through Systems Manager, and read /shop/ parameters
resource "aws_iam_role" "server" {
  name = "shop-server"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "server_ssm" {
  role       = aws_iam_role.server.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy" "server_parameters" {
  name = "read-shop-parameters"
  role = aws_iam_role.server.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["ssm:GetParameter"]
      Resource = "arn:aws:ssm:${var.region}:*:parameter/shop/*"
    }]
  })
}

resource "aws_iam_instance_profile" "server" {
  name = "shop-server"
  role = aws_iam_role.server.name
}

resource "aws_instance" "shop" {
  ami                    = data.aws_ssm_parameter.ubuntu.value
  instance_type          = "m7i-flex.large"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.shop.id]
  iam_instance_profile   = aws_iam_instance_profile.server.name
  user_data = replace(templatefile("${path.module}/server-setup.sh", {
    role = "shop", region = var.region, repository = lower(var.repository)
  }), "\r\n", "\n")
  root_block_device {
    volume_size = 30
  }
  tags = {
    Name = "shop"
    Role = "shop"
  }
}

resource "aws_instance" "payments" {
  ami                    = data.aws_ssm_parameter.ubuntu.value
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.payments.id]
  iam_instance_profile   = aws_iam_instance_profile.server.name
  user_data = replace(templatefile("${path.module}/server-setup.sh", {
    role = "payments", region = var.region, repository = lower(var.repository)
  }), "\r\n", "\n")
  tags = {
    Name = "payments"
    Role = "payments"
  }
}
```
- `assume_role_policy`: **who** may take on the role: EC2 servers.
- The policies: **what** the role may do. `AmazonSSMManagedInstanceCore` lets AWS Systems Manager manage the server: that is how your pipeline will deploy, and how you open a terminal on it, with no SSH port open. The second policy allows reading parameters under `/shop/`, and nothing else.
- `user_data`: the setup script, run at first start. `replace(..., "\r\n", "\n")` turns Windows line endings into Linux ones: VS Code on Windows ends each line with two characters, and Linux would choke on the extra one.

---

## 10. Secrets, in Parameter Store

**Official docs:** [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)

**What it is:** *"Parameter Store is a centralized configuration data store for named values called parameters."* ([AWS](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html))

**In plain words:** on your laptop, the shop's passwords are in `.env`. On AWS, they go in a **secret store**: Terraform makes long random passwords, and keeps them encrypted in Parameter Store, as **SecureString** parameters. The servers read them when they deploy. You never see them, type them, or copy them anywhere.

Create `infra/secrets.tf`:
<!-- test: write infra/secrets.tf -->
```hcl
# Passwords, made by Terraform, kept encrypted in AWS Systems Manager Parameter Store.
# The servers read them when they deploy. They are never in Git, or on your laptop.
resource "random_password" "secret" {
  for_each = toset(["postgres-password", "orders-client-secret", "keycloak-admin-password", "grafana-admin-password"])
  length   = 32
  special  = false
}

resource "aws_ssm_parameter" "secret" {
  for_each = random_password.secret
  name     = "/shop/${each.key}"
  type     = "SecureString"
  value    = each.value.result
}

# Settings that are not secret: where things are.
resource "aws_ssm_parameter" "setting" {
  for_each = {
    "repository"  = lower(var.repository)
    "shop-ip"     = aws_instance.shop.private_ip
    "payments-ip" = aws_instance.payments.private_ip
  }
  name  = "/shop/${each.key}"
  type  = "String"
  value = each.value
}
```
`for_each` makes one resource for each item in a list: four passwords, then three settings. The servers' **private** addresses, such as `10.0.1.25`, are how they reach each other inside the VPC.

---

## 11. Build it

```
cd infra
$account = aws sts get-caller-identity --query Account --output text
terraform init -backend-config="bucket=shop-tfstate-$account" -backend-config="region=ap-south-1"
terraform plan
```
<!-- test: expect "Plan: 29 to add, 0 to change, 0 to destroy." -->
`init` again, because `random` is a new provider. The first line sets `$account` again, in case you closed the terminal since Part 1.

Read the plan: the network, the five firewall rules, the role, the two servers, the secrets. `Plan: 29 to add`. Apply it:
<!-- test: instead "terraform apply -auto-approve" "the test answers yes for you" -->
```
terraform apply
```
<!-- test: expect "Apply complete! Resources: 29 added" -->
Type `yes`. It takes a minute or two. **You'll see** `Apply complete! Resources: 29 added, 0 changed, 0 destroyed.`

Ask AWS for your servers:
```
aws ec2 describe-instances --filters "Name=tag:Project,Values=shop" "Name=instance-state-name,Values=running" --query "Reservations[].Instances[].[Tags[?Key=='Name']|[0].Value,InstanceType,PrivateIpAddress]" --output table
```
<!-- test: expect "m7i-flex.large" -->
**You'll see** a table with `shop` (`m7i-flex.large`) and `payments` (`t3.micro`), with their private addresses, starting `10.0.1.`.

### Look inside a server

In the AWS console, open **EC2 › Instances**, select `shop`, then **Connect › Session Manager › Connect**. A terminal opens in your browser, on the server, through Systems Manager: no SSH port, no key. Wait two or three minutes after `apply`, for the setup script to finish, then type:
<!-- test: show -->
```text
docker --version
ls /opt/shop
```
**You'll see** Docker's version, and your repo's files: the server cloned it. Type `exit` to leave.

Format, and go back to the top of your repo:
```
terraform fmt
cd ..
```

<!-- test: ship "Build the network and the servers with Terraform" -->
Ship it: *"Build the network and the servers with Terraform"*.

---

## Stopping for the day

The servers cost money every hour they exist. If you stop here, remove everything:
<!-- test: show -->
```text
cd infra
terraform destroy
```
Type `yes`. Next time, `terraform apply` in `infra` builds it all again, the same way, in a few minutes. That is the point of infrastructure as code.

---

**Next: [Part 3: Live, with HTTPS, deployed by your pipeline](3-live-with-https.md)**
