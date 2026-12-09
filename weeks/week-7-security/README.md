# Week 7: Security

> **From Sarah, team lead**
>
> Right now, anyone who can reach orders can place an order, and see every order. Before we open the shop to customers, that has to change. This week, customers **sign in** through Keycloak, our identity provider; orders checks **who is asking** on every request; and each customer sees **only their own** orders. Customers will use a simple web shop to do all of it. And our services will stop trusting a shared key: they'll prove who they are with short-lived tokens too.

## What you will have by the end

- Keycloak running, with the shop's customers and the web shop registered
- orders rejecting requests without a valid token (`401`)
- each customer seeing only their own orders
- a web shop container, where customers sign in, order and sign out
- a security bug you found and fixed, before launch
- orders paying with short-lived tokens from Keycloak, instead of a shared key

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Identity, and Keycloak](1-identity-and-keycloak.md) |
| 2 | [Part 2: Your first token](2-your-first-token.md) |
| 3 | [Part 3: Orders checks who is asking](3-orders-checks-who-is-asking.md) |
| 4 | [Part 4: The web shop, and a security incident](4-the-web-shop-and-a-security-incident.md) |
| 5 | [Part 5: Credentials for services](5-credentials-for-services.md) |

## How your work is checked

The grader starts your system, including Keycloak, signs in as the test users, and checks that:
- `keycloak/shop-realm.json` is in your repo
- `POST /orders` without a token answers `401`
- with a token for `alice`, `POST /orders` answers `201`, and the order is alice's
- `GET /orders` for `bob` does not include `alice`'s orders
- `GET /orders/1` (alice's order), asked by `bob`, answers `404`
- the web shop answers on port 3000
- `.gitignore` keeps `token-*.txt` files out of Git
- `docs/incidents/order-access.md` has your incident note
- Keycloak knows orders as a client, `compose.yaml` no longer passes `PAYMENTS_API_KEY`, and an order is still paid
- the payments tests pass

## Interview questions you can answer after this week

- What is the difference between authentication and authorisation?
- What are OAuth 2.0 and OpenID Connect?
- What is a JWT, and how does a service check one?
- What is broken access control?
- How should one service prove who it is to another?
- Why are long-lived secrets risky?

---

**Start: [Part 1: Identity, and Keycloak](1-identity-and-keycloak.md)**
