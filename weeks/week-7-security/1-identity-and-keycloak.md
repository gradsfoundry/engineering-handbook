# Part 1: Identity, and Keycloak

[Week 7](README.md) › Part 1 of 5

The ideas behind identity and access, and Keycloak running in your system.

---

## 1. Identity and access management

**Official docs:** [What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) (AWS)

**What it is:** *"AWS Identity and Access Management (IAM) is a web service that helps you securely control access to AWS resources."* ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html))

**In plain words:** **identity and access management** (IAM) answers two questions for every request: *who are you?* and *what are you allowed to do?* Every cloud has an IAM service for its own resources, and every application needs the same for its users. The ideas are the same everywhere:

| Term | Meaning | In the shop |
|---|---|---|
| **Identity** | who someone (or something) is | the customer `alice` |
| **Authentication** | proving that identity | Alice signs in with her password |
| **Authorisation** | deciding what that identity may do | Alice may see her own orders, not Bob's |
| **Role** | a named set of permissions, given to identities | `customer` |
| **Least privilege** | give each identity only the access it needs | customers cannot see other customers' orders |

Authentication comes first, then authorisation: a service must know **who** is asking before it can decide **what** they may do.

---

## 2. OAuth 2.0, OpenID Connect and tokens

**Official docs:** [OAuth 2.0](https://oauth.net/2/), [How OpenID Connect works](https://openid.net/developers/how-connect-works/), [Introduction to JWT](https://www.jwt.io/introduction)

**What it is:**
- *"OAuth 2.0 is the industry-standard protocol for authorization."* ([oauth.net](https://oauth.net/2/))
- *"OpenID Connect is an interoperable authentication protocol based on the OAuth 2.0 framework of specifications"* ([OpenID Foundation](https://openid.net/developers/how-connect-works/))
- *"JSON Web Token (JWT) is an open standard ... that defines a compact and self-contained way for securely transmitting information between parties as a JSON object."* ([jwt.io](https://www.jwt.io/introduction))

**In plain words:** services should not handle passwords. Instead, a dedicated **identity provider** signs people in, and gives the app a **token**: a short-lived pass that says who the person is. The app sends the token with every request, and each service checks it.

- **OAuth 2.0** is the standard way to get and use tokens.
- **OpenID Connect** (OIDC) adds sign-in on top: it tells the app *who* signed in.
- A **JWT** is the token's format: JSON, **signed** by the identity provider. Anyone can read it; nobody can change it without breaking the signature. A service checks the signature with the provider's **public key**.

This is how "Sign in with Google" works, and how most companies' internal systems work.

---

## 3. Keycloak

**Official docs:** [Keycloak](https://www.keycloak.org/), [Server administration guide](https://www.keycloak.org/docs/latest/server_admin/)

**What it is:** *"Open Source Identity and Access Management"* ([keycloak.org](https://www.keycloak.org/))

**In plain words:** an identity provider you run yourself. It stores users and roles, shows the sign-in page, and issues tokens using OAuth 2.0 and OpenID Connect.

Keycloak groups everything for one application into a **realm**. The team has prepared the shop's realm, in the handbook, in `weeks/week-7-security/code/keycloak/shop-realm.json`. It contains:
- the role `customer`;
- two test customers: `alice` (password `alice-password`) and `bob` (password `bob-password`);
- a **client** called `shop-app`: the web shop, registered so Keycloak knows it may sign people in.
- `"sslRequired": "none"`: allow sign-in over plain HTTP. On your laptop there is no HTTPS, and Keycloak would otherwise refuse with *"HTTPS required"*. In production, sign-in always uses HTTPS.

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b add-keycloak
mkdir keycloak
cp $HOME/gradsfoundry/engineering-handbook/weeks/week-7-security/code/keycloak/shop-realm.json keycloak/
```

Add Keycloak to `compose.yaml`, under `services:`, just above the `volumes:` line at the bottom:
<!-- test: insert compose.yaml before "volumes:\n  db-data:" -->
```yaml
  keycloak:
    image: quay.io/keycloak/keycloak:26.8
    command: start-dev --import-realm
    ports:
      - "8080:8080"
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KC_HOSTNAME: http://localhost:8080
      KC_HOSTNAME_BACKCHANNEL_DYNAMIC: "true"
    volumes:
      - ./keycloak:/opt/keycloak/data/import
```
- `start-dev --import-realm`: start in development mode (simple, without HTTPS: for laptops only), and load the realm files in `/opt/keycloak/data/import`.
- `KC_BOOTSTRAP_ADMIN_...`: the first administrator account, for Keycloak's admin console.
- `KC_HOSTNAME`: the address Keycloak uses for itself in every token. Part 3 explains why it matters.

Add the admin password to `.env`, with a value of your own:
<!-- test: append .env -->
```text
KEYCLOAK_ADMIN_PASSWORD=choose-an-admin-password
```
Start Keycloak:
```
docker compose up -d keycloak
docker compose logs keycloak --tail 5
```
It takes up to a minute the first time. Wait until the log shows `Listening on: http://0.0.0.0:8080`.
<!-- test: wait-url "http://localhost:8080/realms/shop" 240 -->
<!-- test: run "docker compose logs keycloak" -->
<!-- test: expect "Listening on: http://0.0.0.0:8080" -->

### Look around

The shop realm already allows plain HTTP. Keycloak's own admin realm, `master`, does not, so its sign-in page would refuse you with *"HTTPS required"*. On your laptop only, allow it, with Keycloak's admin tool inside the container (replace `your-admin-password` with yours):
```
docker compose exec keycloak /opt/keycloak/bin/kcadm.sh update realms/master -s sslRequired=NONE --server http://localhost:8080 --realm master --user admin --password your-admin-password
```
`docker compose exec keycloak ...` runs a command inside the running Keycloak container.

Open **http://localhost:8080**, and sign in as `admin` with your admin password. Choose the realm **shop** (top left). Then look at:
- **Users**: `alice` and `bob`.
- **Realm roles**: `customer`. Open it, then **Users in role**: both customers.
- **Clients → shop-app**: the web shop. Its **Valid redirect URIs** says where Keycloak may send people after they sign in.
<!-- test: kc-realm -->

Ship it: *"Add Keycloak, with the shop realm"*.
<!-- test: ship "Add Keycloak, with the shop realm" -->

---

**Next: [Part 2: Your first token](2-your-first-token.md)**
