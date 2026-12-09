# Part 5: Credentials for services

[Week 7](README.md) › Part 5 of 5

Replace the shared payments key with short-lived tokens: orders proves who it is to payments, the same way customers prove who they are to orders.

---

## 11. Secrets, keys and tokens

> **From Sarah**
>
> Customers now sign in with tokens. But orders still calls payments with the API key we chose in week 3. It never expires, and the same value sits in `.env` on every laptop and server that runs the shop. If it leaks, anyone who can reach payments can charge cards, for as long as we keep that key. Let's have payments trust a short-lived token from Keycloak instead, like orders does.

Every request between people and services carries some kind of **credential**: something that proves who is asking. The shop already has three kinds:

| Credential | In the shop | Who knows it | Expires |
|---|---|---|---|
| Password | alice's password | alice, and Keycloak | when she changes it |
| Shared secret (API key) | `PAYMENTS_API_KEY` | orders and payments: the same value in both | never |
| Short-lived token | alice's token, from Keycloak | whoever it was issued to | after 5 minutes |

The shared key is the weakest. It says nothing about **who** is calling, it never expires, and every copy is one more place it can leak from.

**Official docs:** [OAuth 2.0: the client credentials grant](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4) (RFC 6749, section 4.4)

> *"The client can request an access token using only its client credentials (or other supported means of authentication) when the client is requesting access to the protected resources under its control, or those of another resource owner that have been previously arranged with the authorization server."*

**In plain words:** a service signs in as itself. Orders sends its own client ID and secret to Keycloak, and gets back a token that lasts 5 minutes. The token says it was issued to `orders`, and that it is meant for `payments`. Payments checks it with Keycloak's public keys, exactly as orders checks customers' tokens.

Orders still has a secret, so why is this better?
- **Payments holds no secret at all.** Only orders and Keycloak know the orders secret.
- **Only tokens travel between services.** A stolen token is useless 5 minutes later.
- **Each token says who it was issued to, and who it is for.** Payments refuses tokens issued to anyone but orders.
- **One place to change it.** A new secret goes into Keycloak and orders, and nothing else.

---

## 12. Register orders in Keycloak

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b service-tokens
```
In Keycloak, an application or service that asks for tokens is a **client**. The web shop is one already: `shop-app`. Add orders as a second one. In `keycloak/shop-realm.json`, on the line after `"clients": [`, add:
<!-- test: insert keycloak/shop-realm.json after "\"clients\": [" -->
```json
    {
      "clientId": "orders",
      "name": "The orders service",
      "publicClient": false,
      "serviceAccountsEnabled": true,
      "standardFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "secret": "${ORDERS_CLIENT_SECRET}",
      "protocolMappers": [
        {
          "name": "for payments",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-audience-mapper",
          "config": {
            "included.custom.audience": "payments",
            "access.token.claim": "true"
          }
        }
      ]
    },
```
- `"publicClient": false`: orders must prove who it is with its secret. (The web shop is public: code in a browser can't keep a secret.)
- `"serviceAccountsEnabled": true`: orders may get tokens for itself, with the client credentials grant. No person ever signs in through this client.
- `"secret": "${ORDERS_CLIENT_SECRET}"`: Keycloak reads the value from an environment variable when it imports the realm, so the secret is never in Git.
- The **protocol mapper** adds `payments` to the token's **audience** (its `aud` claim): who the token is for.

In `.env`, replace the `PAYMENTS_API_KEY` line with a secret of your own:
<!-- test: replace .env "PAYMENTS_API_KEY=" -->
```text
ORDERS_CLIENT_SECRET=choose-a-long-random-secret
```

In `compose.yaml`, give Keycloak the secret. Add to Keycloak's `environment`:
<!-- test: insert compose.yaml after "      KC_HOSTNAME_BACKCHANNEL_DYNAMIC: \"true\"" -->
```yaml
      ORDERS_CLIENT_SECRET: ${ORDERS_CLIENT_SECRET}
```
Restart Keycloak, so it imports the realm again:
```
docker compose up -d keycloak
```
<!-- test: wait-url "http://localhost:8080/realms/shop" 240 -->
Compose recreates Keycloak, because its settings changed. Wait until http://localhost:8080/realms/shop answers, then ask Keycloak for a token, as orders. Use the secret you put in `.env`:
```
curl.exe -s -X POST http://localhost:8080/realms/shop/protocol/openid-connect/token -d grant_type=client_credentials -d client_id=orders -d client_secret=choose-a-long-random-secret
```
<!-- test: expect "\"expires_in\":300" -->
**You'll see** a JSON answer with an `access_token`, and `"expires_in":300`: the token lasts 300 seconds. Now try a wrong secret:
```
curl.exe -s -X POST http://localhost:8080/realms/shop/protocol/openid-connect/token -d grant_type=client_credentials -d client_id=orders -d client_secret=wrong
```
<!-- test: expect "unauthorized_client" -->
**You'll see** `"error":"unauthorized_client"`. No secret, no token.

---

## 13. Orders gets a token

Orders must now ask Keycloak for a token before it calls payments, and send it in the `Authorization` header. It should not ask for a new token on every order: one token is good for 5 minutes, so orders keeps it, and asks for a new one shortly before it expires.

In `services/orders/main.py`, add `import time` after `import os`:
<!-- test: insert services/orders/main.py after "import os" -->
```python
import time
```
Replace the `PAYMENTS_API_KEY` setting with two new ones:
<!-- test: replace services/orders/main.py "PAYMENTS_API_KEY = os.environ.get(" -->
```python
ORDERS_CLIENT_SECRET = os.environ.get("ORDERS_CLIENT_SECRET", "")
TOKEN_URL = os.environ.get("TOKEN_URL", "http://localhost:8080/realms/shop/protocol/openid-connect/token")
```
Add this before `def charge`:
<!-- test: insert services/orders/main.py before "def charge(" -->
```python
service_token_cache = {"value": "", "expires": 0.0}


def service_token():
    """A short-lived token for calling payments, from Keycloak. Reused until it is about to expire."""
    if time.time() > service_token_cache["expires"] - 30:
        try:
            r = httpx.post(TOKEN_URL, timeout=5, data={
                "grant_type": "client_credentials", "client_id": "orders", "client_secret": ORDERS_CLIENT_SECRET})
            r.raise_for_status()
        except httpx.HTTPError as e:
            logger.error("no token for payments", extra={"fields": {"url": TOKEN_URL, "error": str(e)}})
            raise HTTPException(status_code=502, detail="could not get a token to call payments")
        answer = r.json()
        service_token_cache["value"] = answer["access_token"]
        service_token_cache["expires"] = time.time() + answer["expires_in"]
    return service_token_cache["value"]

```
Step by step:
- If there is no token yet, or it expires in less than 30 seconds, orders asks Keycloak for a new one: the same request as your `curl.exe` above.
- If Keycloak can't be reached, or refuses, orders logs why and answers `502`, the same way it does when payments is down.
- Otherwise, it keeps the token, and when it expires.

In `charge`, send the token instead of the key. Replace the `headers=` line with:
<!-- test: replace services/orders/main.py "headers={\"X-API-Key\": PAYMENTS_API_KEY}," -->
```python
                       headers={"Authorization": f"Bearer {service_token()}"},
```
Orders' tests still pass: they stand in for payments, so they never ask Keycloak.
```
cd services/orders
uv run pytest
cd ../..
```
<!-- test: expect "passed" -->

In `compose.yaml`, under `orders:`, replace the `PAYMENTS_API_KEY` line with:
<!-- test: replace compose.yaml "PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}" -->
```yaml
      ORDERS_CLIENT_SECRET: ${ORDERS_CLIENT_SECRET}
      TOKEN_URL: http://keycloak:8080/realms/shop/protocol/openid-connect/token
```
Inside the containers, orders reaches Keycloak by name, at `keycloak:8080`.

---

## 14. Payments checks tokens

> **From Arun**
>
> I've changed payments to accept only tokens from Keycloak that were issued to orders, for payments. The API key is gone. It's in the handbook, with tests.

Copy Arun's new payments code into your repo:
```
cp $HOME/gradsfoundry/engineering-handbook/weeks/week-7-security/code/payments/* services/payments/
```
Open `services/payments/main.py`, and read the `caller` function. It checks the token the same way orders checks customers' tokens, plus two more rules:
- `audience="payments"`: the token must be meant for payments. A token for any other service is refused, with `401`.
- `claims.get("azp") != ALLOWED_CALLER`: the token must have been issued to orders. `azp` (*authorized party*) is the client that asked for the token. Any other client, even a valid one like `shop-app`, gets `403 Forbidden`.

Run Arun's tests:
```
cd services/payments
uv run pytest
cd ../..
```
<!-- test: expect "8 passed" -->
**You'll see** `8 passed`. The tests sign their own tokens with a test key, standing in for Keycloak: an expired token, a token for another service, a token issued to the web shop, and the old API key are all refused.

Tell payments where Keycloak is. In `compose.yaml`, under `payments:`, replace the `PAYMENTS_API_KEY` line with:
<!-- test: replace compose.yaml "PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}" -->
```yaml
      AUTH_ISSUER: http://localhost:8080/realms/shop
      AUTH_JWKS_URL: http://keycloak:8080/realms/shop/protocol/openid-connect/certs
```

The key `PAYMENTS_API_KEY` is now gone from `compose.yaml`, `.env` and the code.

---

## 15. Try it

Rebuild and restart the shop:
```
docker compose build
docker compose up -d
```
<!-- test: wait-url "http://localhost:8080/realms/shop" 240 -->
Place an order as alice:
```
python tools/sign-in.py alice
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -H "@token-alice.txt" -d "@services/orders/order.json"
```
<!-- test: expect "\"status\":\"paid\"" -->
**You'll see** the order, with `"status":"paid"`. Look at payments' log:
```
docker compose logs payments --tail 3
```
<!-- test: expect "for orders" -->
**You'll see** a line ending in `approved, for orders`: payments checked orders' token, and knows who is calling. Open http://localhost:3000, sign in as bob, and order something: the web shop works as before.

<!-- test: ship "Orders pays with short-lived tokens, not a shared key" -->
Ship it: *"Orders pays with short-lived tokens, not a shared key"*.

---

## Where this goes next

Orders still holds one secret: the one it uses to get its tokens. Large platforms remove even that. The platform itself vouches for each running service, and hands it short-lived credentials automatically, so there is nothing to store or leak. This is called **workload identity**:
- **SPIFFE** is the open standard for it, and **SPIRE** a system that implements it. Both are projects of the Cloud Native Computing Foundation: [spiffe.io](https://spiffe.io/).
- Every cloud has its own version. In AWS, a server or a pipeline takes on an **IAM role**, and receives temporary credentials for it.

Next week, your pipeline deploys to AWS in exactly this way: GitHub Actions proves who it is with a short-lived token, and AWS gives it temporary credentials. No AWS key is stored anywhere.

---

## Week 7 complete

Customers sign in through Keycloak, in a web shop. Orders checks every token, and every customer sees only their own orders. You found and fixed the most common security flaw in web applications, before launch. And services now trust short-lived tokens, not a shared key.

### Interview questions

**What is the difference between authentication and authorisation?**
Authentication proves who someone is, for example by signing in. Authorisation decides what they may do, for example seeing only their own orders. Authentication comes first.

**What are OAuth 2.0 and OpenID Connect?**
OAuth 2.0 is the standard protocol for issuing and using access tokens. OpenID Connect builds on it to sign users in, so the application learns who the user is.

**What is a JWT, and how does a service check one?**
A signed JSON token with claims such as the user, the issuer and the expiry. The service checks the signature with the identity provider's public key, and checks the issuer and expiry, before trusting any claim.

**What is broken access control?**
When a signed-in user can reach data or actions that are not theirs, for example by changing an ID in a URL. The fix is to check ownership on every request, and test it.

**How should one service prove who it is to another?**
With a short-lived token, not a shared key: for example, OAuth 2.0's client credentials grant. The receiving service checks who the token was issued to, and that it is meant for it. Better still is workload identity, such as SPIFFE or cloud IAM roles, where the platform issues the credentials and nothing is stored.

**Why are long-lived secrets risky?**
They are copied to many places, they never expire, and they say nothing about who is using them. A leaked one works until someone notices, and changes it everywhere.

---

## Your journey so far

In seven weeks you have built, from a single health check, a shop with two services and a database, tested, containerised and built by a CI/CD pipeline, observable with logs, metrics and alerts, and secured with sign-in, access control and short-lived service tokens. Every step is in your repo, through pull requests, with incident notes along the way.

When someone asks *"Tell me about something you have built"*, start with the system, explain one decision, and tell the story of one incident.

---

**Next week: [Week 8: Cloud: networking and AWS](../week-8-cloud/README.md)**
