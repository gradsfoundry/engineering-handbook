# Part 1: Your AWS account, and Terraform

[Week 8](README.md) › Part 1 of 4

Open your AWS account, sign in to it from the terminal without storing a key, and create your first resource with Terraform: a budget alert.

---

## 1. The cloud, and AWS

**Official docs:** [What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/) (AWS)

**What it is:** *"Cloud computing is the on-demand delivery of IT resources over the Internet with pay-as-you-go pricing."* ([AWS](https://aws.amazon.com/what-is-cloud-computing/))

**In plain words:** instead of buying servers, you rent them, by the hour, and create or remove them in minutes. **AWS** (Amazon Web Services) is the largest cloud provider. Azure and Google Cloud work the same way, with different names.

### What it costs

**Official docs:** [Free Tier usage for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)

New AWS accounts get the **Free Tier**. In AWS's words, you *"Receive USD $100 sign-up credit and earn up to $100 in additional credits"*, and *"Your Free Tier lasts for 6 months from the date you created your account, or when your credits are used up, whichever happens first."*

Credits are spent on what runs. This week uses less than USD 0.20 an hour while everything is running, and almost nothing once you remove it. Removing everything at the end of each session is part of the job: teams that forget pay for it.

---

## 2. Your AWS account

Sign up at [aws.amazon.com](https://aws.amazon.com/), with **Create an AWS account**. Choose the **Free** plan when asked.

- Use your personal email, as for GitHub.
- AWS asks for a card to check who you are. In India, a debit or credit card with **international transactions** turned on usually works; some RuPay cards are refused. AWS may place a small, temporary charge to check the card.
- Choose **Asia Pacific (Mumbai)** if asked for a Region. It is closest to India.

The email and password you signed up with are the account's **root user**: it can do anything, including close the account. Protect it now. In the AWS console, open your account name (top right) › **Security credentials** › **Multi-factor authentication (MFA)** › **Assign MFA device**, and follow the steps with an authenticator app on your phone. Every sign-in will then need your password *and* a code from your phone.

---

## 3. The AWS CLI

The **AWS CLI** is AWS's command-line tool. Check whether you already have it:
<!-- test: install aws -->
```
aws --version
```
<!-- test: expect "aws-cli/2." -->
**You'll see:** `aws-cli/2.33.0` (or newer; you need at least `2.32`). If you see an error, or an older version, install it from [the AWS CLI install guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (**Windows**), then close and reopen VS Code.

### Sign in, without a stored key

**Official docs:** [Login for AWS local development using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)

For years, the AWS CLI used **access keys**: a long-lived ID and secret saved in a file on your laptop. They are exactly the kind of secret week 7 taught you to avoid. Today you sign in through the browser instead, and the CLI gets short-lived credentials:
<!-- test: instead "aws sts get-caller-identity" "signs in through a browser; this test uses the AWS credentials in .env" -->
```
aws login
```
Your browser opens. Sign in to AWS, choose your account, and go back to the terminal. AWS's guide says the CLI *"will automatically refresh the cached credentials every 15 minutes as needed"*, for up to 12 hours. After that, run `aws login` again.

Set your Region, and check who you are:
```
aws configure set region ap-south-1
aws sts get-caller-identity
```
<!-- test: expect "\"Account\"" -->
**You'll see** your 12-digit `Account` number, and an `Arn` that ends in `:root`. `ap-south-1` is the code for Mumbai.

---

## 4. Terraform

**Official docs:** [What is Terraform?](https://developer.hashicorp.com/terraform/intro)

**What it is:** *"Terraform is an infrastructure as code tool that lets you build, change, and version cloud and on-prem resources safely and efficiently."* ([HashiCorp](https://developer.hashicorp.com/terraform/intro))

**In plain words:** you could click through the AWS console to create a network and servers. But then nobody knows exactly what was clicked, and nobody can do it again the same way. With Terraform, you **describe** what should exist, in files, in Git. Terraform compares that with what exists, shows you the difference, and makes AWS match. This is **infrastructure as code**.

Three commands do almost everything:
- `terraform plan`: shows what would change, without changing anything.
- `terraform apply`: makes the changes, after you type `yes`.
- `terraform destroy`: removes everything Terraform created.

Check whether you have Terraform:
<!-- test: install terraform -->
```
terraform -version
```
<!-- test: expect "Terraform v1." -->
**You'll see:** `Terraform v1.17.3` (or newer). If you see an error, install it from [the Terraform install page](https://developer.hashicorp.com/terraform/install) (**Windows**: the AMD64 download; put `terraform.exe` in a folder on your `PATH`, or run `winget install --id Hashicorp.Terraform -e`), then close and reopen VS Code.

---

## 5. Terraform's state, in S3

**Official docs:** [State](https://developer.hashicorp.com/terraform/language/state), [What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**What it is:** *"Terraform must store state about your workspace's managed infrastructure and configuration."* ([HashiCorp](https://developer.hashicorp.com/terraform/language/state)) *"Amazon Simple Storage Service (Amazon S3) is an object storage service that offers industry-leading scalability, data availability, security, and performance."* ([AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html))

**In plain words:** Terraform keeps a record, the **state**, of everything it created, so it knows what to change or remove next time. Teams keep the state in shared storage, not on one laptop. On AWS, that is an **S3 bucket**: a named place to store files. The state can contain secrets, so it never goes in Git.

Make a bucket for it. Bucket names are unique across all of AWS, so yours includes your account number:
```
$account = aws sts get-caller-identity --query Account --output text
aws s3 mb "s3://shop-tfstate-$account"
```
<!-- test: expect "make_bucket: shop-tfstate-" -->
**You'll see:** `make_bucket: shop-tfstate-` and your account number. `$account` is a PowerShell variable: it holds your account number until you close the terminal.

---

## 6. Your first Terraform: a budget alert

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b start-infrastructure
mkdir infra
```
Terraform reads every `.tf` file in a folder. Create `infra/main.tf`:
<!-- test: write infra/main.tf -->
```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
    http = {
      source  = "hashicorp/http"
      version = "~> 3.4"
    }
  }
  backend "s3" {
    key          = "shop.tfstate"
    use_lockfile = true
  }
}

provider "aws" {
  region = var.region
  default_tags {
    tags = {
      Project = "shop"
    }
  }
}

variable "region" {
  description = "The AWS Region the shop runs in"
  type        = string
  default     = "ap-south-1"
}

variable "repository" {
  description = "Your GitHub repo, as owner/name"
  type        = string
}

variable "alert_email" {
  description = "Where AWS sends budget alerts"
  type        = string
}
```
- `required_providers`: the plugins Terraform uses to talk to AWS, to make random passwords (Part 2), and to read your repo's details from GitHub (Part 3).
- `backend "s3"`: keep the state in S3, in the file `shop.tfstate`. `use_lockfile` stops two people changing the same infrastructure at once.
- `default_tags`: every resource gets the tag `Project = shop`, so you can always find, and remove, what belongs to the shop.
- `variable`: settings, with a description. `repository` and `alert_email` have no default: you give them next.

Give your settings in `infra/terraform.tfvars`, with your own username and email:
<!-- test: write infra/terraform.tfvars -->
```hcl
repository  = "your-username/cloud-native-grocery-shop"
alert_email = "your-email@example.com"
```
Your email should not be in a public repo, and Terraform's working files and state must never be. Add to `.gitignore`:
<!-- test: append .gitignore -->
```text
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
```

Now the budget. Create `infra/budget.tf`:
<!-- test: write infra/budget.tf -->
```hcl
resource "aws_budgets_budget" "monthly" {
  name         = "shop-monthly"
  budget_type  = "COST"
  limit_amount = "10"
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 50
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_email_addresses = [var.alert_email]
  }
}
```
**Official docs:** [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html): *"You can use AWS Budgets to track and take action on your AWS costs and usage."*

A `resource` block is one thing that should exist: here, a monthly budget of USD 10, which emails you when actual costs pass 50%, USD 5.

### Plan, and apply

```
cd infra
terraform init -backend-config="bucket=shop-tfstate-$account" -backend-config="region=ap-south-1"
```
<!-- test: expect "Terraform has been successfully initialized" -->
`terraform init` downloads the providers, and connects to your state bucket. You run it once per folder, and again whenever you add a provider.
```
terraform plan
```
<!-- test: expect "Plan: 1 to add, 0 to change, 0 to destroy." -->
**You'll see** the budget Terraform would create, marked `+`, and `Plan: 1 to add, 0 to change, 0 to destroy.` Nothing has changed yet. Now make it so:
<!-- test: instead "terraform apply -auto-approve" "the test answers yes for you" -->
```
terraform apply
```
Terraform shows the plan again, and asks *"Do you want to perform these actions?"*. Read it, type `yes`, and press **Enter**.

<!-- test: expect "Apply complete! Resources: 1 added" -->
**You'll see** `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.` Open **Billing and Cost Management › Budgets** in the AWS console: `shop-monthly` is there.

Format your files the standard way, and go back to the top of your repo:
```
terraform fmt
cd ..
```

<!-- test: ship "Start the shop's infrastructure with Terraform" -->
Ship it: *"Start the shop's infrastructure with Terraform"*. Commit `infra/main.tf`, `infra/budget.tf`, `.gitignore`, and `infra/.terraform.lock.hcl`, which pins the providers' exact versions. `git status` should not show `terraform.tfvars` or `.terraform/`.

---

**Next: [Part 2: The network, and the servers](2-the-network-and-the-servers.md)**
