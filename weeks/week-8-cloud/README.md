# Week 8: Cloud: networking and AWS

> **From Sarah, team lead**
>
> The shop works on every laptop. Now it goes live, on AWS, where customers can reach it from their phones. We describe everything we create there in code, with Terraform, so we can build it again in minutes, review every change, and remove all of it when we are done. Our pipeline deploys each merge, and it signs in to AWS without a stored key.

## What you will have by the end

- your own AWS account, with a budget alert
- a private network on AWS, with firewalls that let in only what each server needs
- two servers: one for the shop, one for payments
- the shop live at its own `https://` address, deployed by your pipeline on every merge
- the same dashboard and alert as week 6, watching the live shop
- an incident: orders can't reach payments
- everything removed again with one command, so nothing keeps costing money

```text
                        your pipeline (GitHub Actions)
                                  │ deploys, with a short-lived token
                                  ▼
 customer ──https──► CloudFront ──► shop server ─────────► payments server
                                    web shop, orders,        payments
                                    Keycloak, PostgreSQL,
                                    Prometheus, Loki, Grafana
                     └──────────── your network on AWS (VPC) ────────────┘
```

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Your AWS account, and Terraform](1-your-aws-account-and-terraform.md) |
| 2 | [Part 2: The network, and the servers](2-the-network-and-the-servers.md) |
| 3–4 | [Part 3: Live, with HTTPS, deployed by your pipeline](3-live-with-https.md) |
| 5 | [Part 4: Orders can't reach payments](4-orders-cant-reach-payments.md) |

## Cost: read this first

AWS charges for what runs, by the hour. New accounts get free credits (Part 1 explains them), and this week is designed to use only a small part of them, **if you remove everything at the end of every session**:
- Part 1 sets a budget alert, which emails you if costs pass USD 5.
- At the end of each day, run `terraform destroy`. Part 2 shows how.
- The next day, `terraform apply` builds it all again, in about 10 minutes.

Never leave the servers running overnight "just in case".

## How your work is checked

The grader cannot see your AWS account. It checks your code, in your pull requests:
- `infra/` has the Terraform for the state, the budget, the network, the servers, CloudFront and the pipeline's role
- `.gitignore` keeps Terraform's state and your settings out of Git
- your CI workflow deploys with `id-token: write` and `role-to-assume`, with no AWS key, and passes on `main`
- `deploy/` has the files the servers run
- `docs/incidents/orders-cant-reach-payments.md` has your incident note

Everything from weeks 1 to 7 must keep working on your laptop too.

## Interview questions you can answer after this week

- What is infrastructure as code, and why use it?
- What are a VPC, a subnet and a security group?
- How does your pipeline deploy to AWS without a stored key?
- Where does HTTPS end in your system, and why?
- How do you keep cloud costs under control?

---

**Start: [Part 1: Your AWS account, and Terraform](1-your-aws-account-and-terraform.md)**
