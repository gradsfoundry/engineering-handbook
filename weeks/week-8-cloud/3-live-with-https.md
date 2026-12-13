# Part 3: Live, with HTTPS, deployed by your pipeline

[Week 8](README.md) › Part 3 of 4

Put the shop on the servers, behind CloudFront for HTTPS, and let your pipeline deploy every merge, signing in to AWS with no stored key. Then open your shop on your phone.

If you ran `terraform destroy` at the end of Part 2, run `terraform apply` in `infra` first, and wait three minutes for the servers to finish setting up.

---

## 12. What the servers run

> **From Sarah**
>
> I've put the files the servers need in the handbook, in `deploy/`. Read them before you copy them: you'll be the one fixing this at 2 a.m.

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b deploy-to-aws
mkdir deploy
cp $HOME/gradsfoundry/engineering-handbook/weeks/week-8-cloud/code/deploy/* deploy/
```
Open each file in VS Code:
- **`compose.shop.yaml`**: the shop server's containers. Like your `compose.yaml`, with three differences:
  - orders comes from your registry, `ghcr.io/...`, at the commit being deployed, instead of being built on the server. What runs in production is exactly what CI tested and pushed.
  - a **gateway** container (nginx) is the only one that takes traffic from outside, on port 80.
  - settings such as `${SHOP_URL}` and passwords such as `${POSTGRES_PASSWORD}` come from Parameter Store.
- **`compose.payments.yaml`**: payments alone, for the payments server. It reaches Keycloak at the shop server's private address.
- **`nginx.conf`**: the gateway sends each path to the right container: `/` to the web shop's files, `/api/` to orders, `/realms/` to Keycloak, `/grafana/` to Grafana. One address for everything, so the browser never needs another. Keycloak's admin console has no path here: it stays private.
- **`config.js`**: the web shop's settings, for AWS: Keycloak and orders are at this page's own address, plus a path.
- **`grafana-dashboards.yml`** and **`grafana-alerts.yml`**: your week 6 dashboard and alert, loaded from files, so they are there on every new server.
- **`deploy.sh`**: what the pipeline runs on each server: read the settings and secrets from Parameter Store into `deploy/.env`, download the new images, and restart what changed.

Teams call this **configuration as code**: the dashboard and the alert you clicked together in week 6 are now files, reviewed in pull requests like everything else.

### Let Keycloak send people back to the shop

After signing in, Keycloak sends the browser back to the web shop, but only to addresses on the `shop-app` client's list. On AWS, the shop and Keycloak share one address, so a path relative to it is enough. In `keycloak/shop-realm.json`, in the `shop-app` client, add `"/*"` to `redirectUris`, `"+"` to `webOrigins`, and set `post.logout.redirect.uris` to `"+"`:
<!-- test: edit keycloak/shop-realm.json "\"http://localhost:3000/*\"\n      ]," => "\"http://localhost:3000/*\",\n        \"/*\"\n      ]," -->
<!-- test: edit keycloak/shop-realm.json "\"http://localhost:3000\"\n      ]," => "\"http://localhost:3000\",\n        \"+\"\n      ]," -->
<!-- test: edit keycloak/shop-realm.json "\"post.logout.redirect.uris\": \"http://localhost:3000/*\"" => "\"post.logout.redirect.uris\": \"+\"" -->
<!-- test: show -->
```json
      "redirectUris": [
        "http://localhost:3000/*",
        "/*"
      ],
      "webOrigins": [
        "http://localhost:3000",
        "+"
      ],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "+"
      }
```
- `"/*"`: any page at Keycloak's own address: on AWS, that is the shop's address.
- `"+"`: the same addresses as the redirect list, for the browser's calls and for signing out.

---

## 13. HTTPS, with CloudFront

**Official docs:** [What is Amazon CloudFront?](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

**What it is:** *"Amazon CloudFront is a web service that speeds up distribution of your static and dynamic web content, such as .html, .css, .js, and image files, to your users."* ([AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html))

**In plain words:** CloudFront has servers in cities around the world, including several in India. Customers connect to the nearest one, over **HTTPS**, and CloudFront passes their requests on to your shop server. Every CloudFront **distribution** gets its own address, such as `https://d1a2b3c4d5e6f7.cloudfront.net`, with a certificate already in place: no domain name to buy.

HTTPS is not optional. Browsers only allow sign-in features like the one the web shop uses on secure pages: on `localhost`, or over HTTPS. Over plain HTTP, on a public address, signing in would not work at all.

Where does the encryption end? At CloudFront. From CloudFront to your server, requests use plain HTTP, and your firewall lets in only CloudFront. Larger systems encrypt that last hop too, with a certificate for their own domain.

Create `infra/cdn.tf`:
<!-- test: write infra/cdn.tf -->
```hcl
# CloudFront: the shop's front door. HTTPS for browsers, on CloudFront's own address.
data "aws_cloudfront_cache_policy" "disabled" {
  name = "Managed-CachingDisabled"
}

data "aws_cloudfront_origin_request_policy" "all_viewer" {
  name = "Managed-AllViewer"
}

resource "aws_cloudfront_distribution" "shop" {
  enabled     = true
  comment     = "The shop"
  price_class = "PriceClass_200"

  origin {
    origin_id   = "shop-server"
    domain_name = aws_instance.shop.public_dns
    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "http-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  default_cache_behavior {
    target_origin_id         = "shop-server"
    viewer_protocol_policy   = "redirect-to-https"
    allowed_methods          = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.all_viewer.id
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }
}

# Where the shop is, for the servers
resource "aws_ssm_parameter" "url" {
  name  = "/shop/url"
  type  = "String"
  value = "https://${aws_cloudfront_distribution.shop.domain_name}"
}
```
- `origin`: where CloudFront sends requests: your shop server's public name, on port 80.
- `viewer_protocol_policy = "redirect-to-https"`: anyone who types `http://` is sent to `https://`.
- `CachingDisabled` and `AllViewer`: pass every request through, with its headers and cookies. CloudFront can also keep copies of files close to customers (**caching**), but a shop's orders change every second, so this one doesn't.
- `PriceClass_200`: use CloudFront's servers in most regions, including India, but not the most expensive ones.

---

## 14. Deploy from your pipeline, with no stored key

**Official docs:** [OpenID Connect in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)

**What it is:** *"OpenID Connect allows your workflows to exchange short-lived tokens directly from your cloud provider."* ([GitHub Docs](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect))

**In plain words:** the same idea as week 7's Part 5, one level up. For every run, GitHub gives your workflow a short-lived token that says *"I am the CI workflow of `your-username/cloud-native-grocery-shop`, on `main`"*. AWS checks it, and gives the workflow temporary credentials for one role, `shop-deploy`, for that run only. No AWS key is stored in GitHub, so there is none to leak.

The role may do one thing: send the deploy command to the shop's two servers, through Systems Manager. Create `infra/github.tf`:
<!-- test: write infra/github.tf -->
```hcl
# Lets your pipeline deploy, with short-lived credentials and no stored AWS key.

# Your account's and your repo's numbers on GitHub. The pipeline's token names them.
data "http" "repo" {
  url = "https://api.github.com/repos/${var.repository}"
}

locals {
  repo         = jsondecode(data.http.repo.response_body)
  main_subject = "repo:${local.repo.owner.login}@${local.repo.owner.id}/${local.repo.name}@${local.repo.id}:ref:refs/heads/main"
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

resource "aws_iam_role" "deploy" {
  name = "shop-deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          "token.actions.githubusercontent.com:sub" = local.main_subject
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "deploy" {
  name = "deploy-the-shop"
  role = aws_iam_role.deploy.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = "ssm:SendCommand"
        Resource = "arn:aws:ssm:${var.region}::document/AWS-RunShellScript"
      },
      {
        Effect    = "Allow"
        Action    = "ssm:SendCommand"
        Resource  = "arn:aws:ec2:${var.region}:*:instance/*"
        Condition = { StringEquals = { "aws:ResourceTag/Project" = "shop" } }
      },
      {
        Effect   = "Allow"
        Action   = ["ssm:GetCommandInvocation", "ssm:ListCommandInvocations"]
        Resource = "*"
      }
    ]
  })
}
```
The `Condition` is the important part: only tokens for **your** repo, on **`main`**, may take on this role. A pull request, a branch, or anyone else's repo gets nothing.

The token names your repo by its numbers as well as its name: *"`repo:OWNER@OWNER-ID/REPO@REPO-ID:ref:refs/heads/BRANCH`"* ([GitHub Docs](https://docs.github.com/en/actions/reference/security/oidc)). The numbers never change, so if someone later takes a name you gave up, their tokens still don't match. The `data "http"` block reads your repo's public details from GitHub's API, and `main_subject` builds that exact text. To see it yourself, open `https://api.github.com/repos/your-username/cloud-native-grocery-shop` in your browser: `id`, and `owner` › `id`.

Create `infra/outputs.tf`, so Terraform prints what you need next:
<!-- test: write infra/outputs.tf -->
```hcl
output "shop_url" {
  description = "Your shop, live"
  value       = "https://${aws_cloudfront_distribution.shop.domain_name}"
}

output "deploy_role" {
  description = "The role your pipeline takes on, to deploy"
  value       = aws_iam_role.deploy.arn
}
```
Build it:
```
cd infra
$account = aws sts get-caller-identity --query Account --output text
terraform init -backend-config="bucket=shop-tfstate-$account" -backend-config="region=ap-south-1"
terraform plan
```
<!-- test: expect "Plan: 5 to add, 0 to change, 0 to destroy." -->
`init` again, because `http` is a new provider. **You'll see** `Plan: 5 to add`: the distribution, the URL setting, and the GitHub sign-in, role and policy.
<!-- test: instead "terraform apply -auto-approve" "the test answers yes for you" -->
```
terraform apply
```
<!-- test: expect "shop_url = \"https://" -->
CloudFront takes a few minutes to reach all its locations. **You'll see** the outputs at the end: `deploy_role`, and `shop_url = "https://....cloudfront.net"`. The shop isn't there yet: nothing is deployed.

Tell your workflow which role to take on. A role's name is not a secret, so it is a repository **variable**, not a secret:
```
gh variable set AWS_DEPLOY_ROLE --body (terraform output -raw deploy_role)
terraform fmt
cd ..
```
`(terraform output -raw deploy_role)` runs that command first, and passes its result in.

### The deploy job

Your workflow already tests every change, and pushes images on every merge. Add a third job that deploys them. In `.github/workflows/ci.yml`, let the workflow also be started by hand, from GitHub: add `workflow_dispatch:` under `on:`:
<!-- test: edit .github/workflows/ci.yml "  push:\n    branches: [main]\n" => "  push:\n    branches: [main]\n  workflow_dispatch:\n" -->
<!-- test: show -->
```yaml
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:
```
and change the `images` job's condition, so a run started by hand builds images too:
<!-- test: edit .github/workflows/ci.yml "    if: github.event_name == 'push'\n" => "    if: github.event_name != 'pull_request'\n" -->
<!-- test: show -->
```yaml
    if: github.event_name != 'pull_request'
```
Then add the job at the end of the file:
<!-- test: append .github/workflows/ci.yml -->
```yaml
  deploy:
    needs: images
    if: github.event_name != 'pull_request' && vars.AWS_DEPLOY_ROLE != ''
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Sign in to AWS, with GitHub's short-lived token
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE }}
          aws-region: ap-south-1
      - name: Deploy on both servers
        run: |
          id=$(aws ssm send-command \
            --document-name AWS-RunShellScript \
            --targets Key=tag:Project,Values=shop \
            --parameters 'commands=["cd /opt/shop && git fetch --quiet origin && git checkout --quiet --force ${{ github.sha }} && bash deploy/deploy.sh ${{ github.sha }}"]' \
            --query Command.CommandId --output text)
          echo "Deploy command: $id"
          for i in $(seq 1 60); do
            sleep 10
            statuses=$(aws ssm list-command-invocations --command-id "$id" --query "CommandInvocations[].Status" --output text)
            echo "Servers: $statuses"
            case "$statuses" in ""|*Pending*|*InProgress*|*Delayed*) continue ;; esac
            break
          done
          aws ssm list-command-invocations --command-id "$id" --details \
            --query "CommandInvocations[].[InstanceName,Status,CommandPlugins[0].Output]" --output text
          test "$(echo $statuses | tr ' ' '\n' | sort -u)" = "Success"
```
Step by step:
- `needs: images`: deploy only images that were tested and pushed.
- `vars.AWS_DEPLOY_ROLE != ''`: deploy only while the variable is set. When you remove everything at the end of the week, you delete the variable, and CI keeps passing without AWS.
- `id-token: write`: lets this job ask GitHub for its short-lived token. Nothing else in the workflow gets it.
- `configure-aws-credentials` exchanges that token for temporary AWS credentials, for `shop-deploy`.
- `aws ssm send-command` runs the deploy on every server tagged `Project = shop`: check out this commit, then `deploy.sh`. The loop waits until both servers report back, prints what they said, and fails the job unless both say `Success`.

### Your images must be public

The servers download your images without signing in to GitHub, so the images must be public, like your repo. On GitHub, open your profile › **Packages** › `cloud-native-grocery-shop/orders`. If it says **Private**: **Package settings** › **Danger Zone** › **Change visibility** › **Public**. Do the same for `cloud-native-grocery-shop/payments`.

<!-- test: ship "Deploy the shop to AWS from the pipeline" -->
Ship it: *"Deploy the shop to AWS from the pipeline"*.

---

## 15. Open your shop

Merging started CI on `main`: tests, then images, then the new deploy job. Watch it on GitHub, in your repo's **Actions** tab, or from the terminal: `gh run watch` asks which run, and shows each job as it goes.
<!-- test: main-ci -->

When **deploy** finishes, open it: the last step's log lists both servers, `shop` and `payments`, each with `Success`, and what `deploy.sh` printed.

Get your shop's address:
```
cd infra
terraform output -raw shop_url
cd ..
```
<!-- test: wait-url "tf:shop_url" 900 -->
Open it in your browser. Then open it on your phone. That is your shop, live on the internet, over HTTPS:
1. **Sign in** as `alice` (password `alice-password`).
2. Order some coffee.
3. Your order appears, **paid**: the web shop called orders on the shop server, which got a token from Keycloak, and called payments on the other server.

Send the link to a friend. It works for them too: anyone can sign in as `bob`.

<!-- test: run "curl.exe -s \"$(terraform -chdir=infra output -raw shop_url)/api/products\"" -->
<!-- test: expect "Ground coffee" -->

### Your dashboard, on AWS

Open your shop's address with `/grafana/` at the end. Grafana asks for a password. It is in Parameter Store, made by Terraform:
```
aws ssm get-parameter --name /shop/grafana-admin-password --with-decryption --query Parameter.Value --output text
```
Sign in as `admin` with it. Open **Dashboards › Shop › Shop**: your week 6 dashboard, now showing the live shop. Place a few more orders on your phone, and watch the requests appear. **Alerting › Alert rules** has **Orders are failing**, from `grafana-alerts.yml`.

Unlike on your laptop, this Grafana is on the internet, so it needs a strong password, and has one. You never typed it, saved it, or committed it.

---

**Next: [Part 4: Orders can't reach payments](4-orders-cant-reach-payments.md)**
