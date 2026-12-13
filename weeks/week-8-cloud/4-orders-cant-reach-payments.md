# Part 4: Orders can't reach payments

[Week 8](README.md) › Part 4 of 4

An incident in the cloud: find it with your alert and your logs, trace it to a firewall rule, fix it in Terraform, and write it up. Then remove everything, so nothing keeps costing money.

---

## 16. The incident

> **From Arun**
>
> I tightened the firewall on the payments server. Only our office network, `10.0.2.0/24`, should be able to reach payments, so I changed its rule to that range instead of "the shop group". Much safer.

Make Arun's change, to see what happens:
```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git checkout main
git pull
git checkout -b fix-payments-network
```
In `infra/network.tf`, in the `payments_from_shop` rule, replace the `referenced_security_group_id` line with:
<!-- test: replace infra/network.tf "  referenced_security_group_id = aws_security_group.shop.id" -->
```hcl
  cidr_ipv4                    = "10.0.2.0/24"
```
Apply it:
```
cd infra
terraform plan
```
<!-- test: expect "aws_vpc_security_group_ingress_rule.payments_from_shop" -->
**You'll see** Terraform change one thing: the `payments_from_shop` rule, from the shop group to `10.0.2.0/24`.
<!-- test: instead "terraform apply -auto-approve" "the test answers yes for you" -->
```
terraform apply
```
<!-- test: expect "Apply complete!" -->
Type `yes`. Now open your shop on your phone, and order something. The page waits, and then: *payments service unreachable*. Try two or three times.
<!-- test: run "curl.exe -s -X POST \"$(terraform output -raw shop_url)/realms/shop/protocol/openid-connect/token\" -d grant_type=password -d client_id=shop-app -d username=alice -d password=alice-password -o $HOME/token-aws.json" -->
<!-- test: run "curl.exe -s -X POST \"$(terraform output -raw shop_url)/api/orders\" -H \"Authorization: Bearer $((Get-Content $HOME/token-aws.json | ConvertFrom-Json).access_token)\" -H \"Content-Type: application/json\" -d \"@../services/orders/order.json\"" -->
<!-- test: expect "payments service unreachable" -->

### Your alert, and your logs

Within a minute, Grafana's alert **Orders are failing** turns **Firing**: open **Alerting › Alert rules** on your shop's `/grafana/`. On a team, it would now be messaging whoever is on call.
<!-- test: show -->

Find out why. In Grafana, open **Explore**, choose **Loki**, switch to **Code**, and run:
<!-- test: show -->
```text
{service="orders"} |= "payments"
```
**You'll see** orders' error lines: `payments unreachable`, with an error ending in **`timed out`**.

### Read the error

The exact error tells you where to look:

| Error | What it means | Where to look |
|---|---|---|
| `401` or `403` from payments | payments answered, and refused | tokens, Keycloak |
| `Connection refused` | the server answered: nothing listens on that port | is payments running? |
| **`timed out`** | **nothing answered at all** | **the network: routes and firewalls** |

A timeout means the request never got an answer. Payments might be fine; something between the two servers is silently dropping the traffic. Security groups do exactly that: traffic that no rule allows is dropped, with no reply.

Ask AWS what the payments firewall allows in:
```
$sg = aws ec2 describe-security-groups --filters "Name=group-name,Values=payments" --query "SecurityGroups[0].GroupId" --output text
aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$sg" --query "SecurityGroupRules[?IsEgress==``false``].[FromPort,CidrIpv4,ReferencedGroupInfo.GroupId]" --output table
```
<!-- test: expect "10.0.2.0/24" -->
**You'll see** port `8001`, allowed only from `10.0.2.0/24`. Your servers are in `10.0.1.0/24`: the shop server's address is not in that range. There is no "office network" in this VPC at all. Arun's rule locked out the one caller payments has.

---

## 17. The fix

Put the rule back, and add a comment so nobody "tightens" it again:
<!-- test: replace infra/network.tf "  cidr_ipv4                    = \"10.0.2.0/24\"" -->
```hcl
  # Allow the shop group, not an address range: it stays right when servers are replaced and get new addresses.
  referenced_security_group_id = aws_security_group.shop.id
```
```
terraform plan
```
<!-- test: expect "aws_vpc_security_group_ingress_rule.payments_from_shop" -->
<!-- test: instead "terraform apply -auto-approve" "the test answers yes for you" -->
```
terraform apply
```
<!-- test: expect "Apply complete!" -->
Type `yes`, and order again on your phone: **paid**. Within a minute or two, the alert goes back to **Normal**.
<!-- test: run "curl.exe -s -X POST \"$(terraform output -raw shop_url)/realms/shop/protocol/openid-connect/token\" -d grant_type=password -d client_id=shop-app -d username=alice -d password=alice-password -o $HOME/token-aws.json" -->
<!-- test: run "curl.exe -s -X POST \"$(terraform output -raw shop_url)/api/orders\" -H \"Authorization: Bearer $((Get-Content $HOME/token-aws.json | ConvertFrom-Json).access_token)\" -H \"Content-Type: application/json\" -d \"@../services/orders/order.json\"" -->
<!-- test: expect "\"status\":\"paid\"" -->

Why was "the shop group" right all along? A rule that names a security group means *"any server in that group"*, whatever its address. Addresses change whenever a server is replaced; the group doesn't. And the group already allows only the shop server: it was as tight as it could be.

```
terraform fmt
cd ..
```

### Write it down

Create `docs/incidents/orders-cant-reach-payments.md`:
<!-- test: write docs/incidents/orders-cant-reach-payments.md -->
```text
# Incident: orders couldn't reach payments on AWS

What happened: every order failed with "payments service unreachable"; the "Orders are failing" alert fired.
Cause: the payments server's security group was changed to allow port 8001 only from 10.0.2.0/24, a range no server is in. Traffic from the shop server was silently dropped.
How we found it: orders' logs in Loki showed "timed out", not 401 or connection refused, so we checked the network; the security group's rules showed the wrong source.
Fix: the rule allows the shop security group again, in Terraform, with a comment explaining why.
Prevention: firewall changes go through a pull request, with terraform plan in the review; rules name security groups, not address ranges, between our own servers.
```

<!-- test: ship "Let orders reach payments again" -->
Ship it: *"Let orders reach payments again"*.

In this incident, Arun's change was applied from a laptop before anyone reviewed it. That is the real lesson: on a team, infrastructure changes go through pull requests, like code, and the plan is part of the review.

---

## 18. Remove everything

The week's work is in your repo. Your last merge started a deploy, so let it finish first. Open your repo's **Actions** tab, and wait until the run for *"Let orders reach payments again"* on `main` shows a green tick, `deploy` included. If you removed the role while that deploy was still signing in to AWS, the deploy would fail, and `main` would end the week red.
<!-- test: main-ci -->

Now remove what runs on AWS, so it stops using your credits. First stop the pipeline deploying:
```
gh variable delete AWS_DEPLOY_ROLE
```
Then remove everything Terraform created:
```
cd infra
```
<!-- test: instead "terraform destroy -auto-approve" "the test answers yes for you" -->
```
terraform destroy
```
<!-- test: expect "Destroy complete!" -->
Read the list, type `yes`. It takes a few minutes, mostly for CloudFront. **You'll see** `Destroy complete! Resources: 35 destroyed.`

Check that nothing is left running:
```
aws ec2 describe-instances --filters "Name=tag:Project,Values=shop" "Name=instance-state-name,Values=pending,running,stopping,stopped" --query "Reservations[].Instances[].InstanceId" --output text
cd ..
```
**You'll see** nothing: no servers. Your state bucket stays: it is nearly empty, and costs almost nothing. Your code, your pipeline and your incident notes are all in your repo.

To bring the shop back, at any time:
<!-- test: show -->
```text
cd infra
terraform apply
gh variable set AWS_DEPLOY_ROLE --body (terraform output -raw deploy_role)
gh workflow run ci.yml
```
Wait three minutes after `apply` before running the workflow, so the servers finish setting up. A new shop has a new address: `terraform output -raw shop_url`.

---

## Week 8 complete

Your shop ran on AWS: in your own network, behind firewalls that let in only what each server needs, over HTTPS, signed in with Keycloak, deployed by your pipeline with no stored key, and watched by your dashboard and alert. All of it is code, in your repo. You built it with one command, handled an incident in it, and removed it with another.

### Interview questions

**What is infrastructure as code, and why use it?**
Describing infrastructure in files, in Git, instead of clicking. Every change is reviewed, the same setup can be built again in minutes, and `terraform plan` shows exactly what will change before it does.

**What are a VPC, a subnet and a security group?**
A VPC is a private network in the cloud. A subnet is a range of addresses inside it, where servers live. A security group is a firewall around a server: it drops all traffic except what its rules allow.

**How does your pipeline deploy to AWS without a stored key?**
With OpenID Connect: GitHub gives each run a short-lived token saying which repo and branch it is. AWS checks it against the role's trust policy, and gives temporary credentials for that role only. Nothing long-lived is stored.

**Where does HTTPS end in your system, and why?**
At CloudFront, which has a certificate for its own address. From CloudFront to the server is plain HTTP, and the server's firewall allows only CloudFront. With our own domain, we would encrypt that hop too.

**How do you keep cloud costs under control?**
A budget alert from day one; tags on every resource; small instance types; and removing everything when it isn't needed, which infrastructure as code makes safe.

**A service can't reach another. How do you find out why?**
Read the exact error. A timeout points to the network: routes or firewalls. Connection refused means nothing is listening. A 401 or 403 means it answered, and refused.

---

## Your journey

In eight weeks you have built, from a single health check, a shop with two services and a database; tested, containerised, and built and deployed by a CI/CD pipeline; observable with logs, metrics and alerts; secured with sign-in, access control and short-lived credentials; and running on AWS, as code. Every step is in your repo, through pull requests, with an incident note for every week.

When someone asks *"Tell me about something you have built"*, start with the system, explain one decision, and tell the story of one incident.
