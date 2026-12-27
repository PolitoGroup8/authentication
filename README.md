# authentication

Keycloak, with the `ticketing` realm. It starts with the full environment of the `configuration`
repository, or alone from this folder: copy `.env.example` to `.env`, fill it in and run
`docker compose up -d --wait`.

At start-up Keycloak imports `realm.json`: roles, clients and test users. The admin console is at
<http://localhost:8180>, with the `KEYCLOAK_ADMIN_*` credentials.

| User | Role | Notes |
|---|---|---|
| `anna` | `CUSTOMER` | Owns the `PENDING_PAYMENT` order of the Sales seed data |
| `ben` | `CUSTOMER` | Owns the `PAID` order of the Sales seed data |
| `oscar` | `ORGANIZER` | |
| `gaia` | `GATE_STAFF` | |

All test users share the password `KEYCLOAK_TEST_USERS_PASSWORD`. To get an access token (valid for
5 minutes), use the `ticketing-test` client, which exists for local development only:

```bash
curl -s http://localhost:8180/realms/ticketing/protocol/openid-connect/token \
  -d grant_type=password -d client_id=ticketing-test \
  -d client_secret=ticketing-test-dev-secret \
  -d username=anna -d password=ticketing-demo
```

Sales calls Payments with a token of its own, not of a user (role `SALES_SERVICE`):

```bash
curl -s http://localhost:8180/realms/ticketing/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=sales-service \
  -d client_secret=sales-service-dev-secret
```

What the services must check in the token:

| Claim | Value |
|---|---|
| `iss` | `http://localhost:8180/realms/ticketing`, in containers too |
| `aud` | `ticketing-api` |
| `sub` | ID of the user |
| `realm_access.roles` | `CUSTOMER`, `ORGANIZER`, `GATE_STAFF` or `SALES_SERVICE` |

The signing keys are at `<base>/realms/ticketing/protocol/openid-connect/certs`, where `<base>` is
`http://localhost:8180` on the host and `http://authentication:8080` in containers.

An existing realm is not imported again: after a change to `realm.json`, delete the container and
start it again. Changes made in the admin console are lost at that point.
