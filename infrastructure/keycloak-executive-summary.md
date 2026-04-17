# Greenstand Keycloak Integration — Executive Summary

**Date:** April 16, 2026
**Author:** Engineering Team
**Status:** Code integration complete — infrastructure setup required

---

## What Was Done

Keycloak authentication has been integrated into **every service** in the Greenstand ecosystem that handles non-public data. All services now share a unified authentication model using the `treetracker` Keycloak realm.

### Changes by Repository

| Repository | Changes Made |
| --- | --- |
| **@treetracker/keycloak** (wallet-app monorepo) | Extended from v1.0→v2.0: added `loginUser()`, `refreshToken()`, `logoutUser()`, `verifyTokenOnline()`, `introspectToken()`, `decodeJwt()`, role-checking utils, and a full Express middleware (`keycloakAuth`, `requireRealmRole`, `requireResourceRole`) with 3 verification strategies |
| **map-config-api** | Realm aligned from `greenstand`→`treetracker`; `keycloak.middleware()` activated; POST `/config` now protected with `keycloak.protect('realm:web-map-manager')` |
| **treetracker-query-api** | New `keycloakAuth.ts` middleware added; optional auth on all read routes (populates `req.user` when token present); required auth on `/raw-captures` write endpoint; env vars added to `.env.example` |
| **bulk-pack-transformer** | New `keycloakAuth.js` middleware; all POST/PUT ingestion routes now require Bearer token; graceful dev-mode bypass when Keycloak URL not configured |
| **treetracker-functions** | Shared `keycloakAuth.js` helper for Knative functions with `verifyKeycloakToken(context)` |
| **treetracker-android** | Full Keycloak auth layer: `KeycloakTokenResponse` (serializable model), `KeycloakApiService` (Retrofit interface for login/refresh/logout), `KeycloakAuthManager` (encrypted token storage, auto-refresh), `KeycloakAuthInterceptor` (OkHttp interceptor attaching Bearer tokens); wired into Koin DI and RetrofitBuilder |
| **treetracker-decisions** | ADR-0013 status updated from "proposed" to "accepted — implementation in progress" |
| **greenstand-documentation** | New `infrastructure/keycloak-integration.md` — comprehensive guide covering architecture, realm config, client setup, env vars, middleware usage, and per-service status |

---

## Next Steps (Require Infrastructure / Admin Access)

### 🔴 Critical (Blocking deployment)

1. **Create Keycloak Clients in Admin Console**
   - `wallet-web` (public, PKCE) — wallet web app
   - `wallet-mobile` (public, PKCE) — React Native & Android
   - `map-config-api` (confidential, bearer-only) — map config service
   - `api-services` (confidential) — query-api, bulk-pack, functions
   - `admin-panel` (public, PKCE) — admin panel SPA
   - Each needs correct redirect URIs, web origins, and allowed grant types

2. **Create Realm Roles in Keycloak**
   - `admin`, `org-manager`, `web-map-manager`, `planter`, `viewer`
   - Assign default roles for new user registrations

3. **Set Environment Variables in K8s Deployments**
   - All services need `PRIVATE_KEYCLOAK_BASE_URL`, `PRIVATE_KEYCLOAK_REALM`, `PRIVATE_KEYCLOAK_CLIENT_ID`, `PRIVATE_KEYCLOAK_CLIENT_SECRET`
   - Update Kubernetes secrets/configmaps for dev, staging, and production

4. **Android: Add `treetracker.keys.properties` entries**
   - Ensure `prod_treetracker_client_id` and `prod_treetracker_client_secret` point to the new Keycloak client
   - Add `androidx.security:security-crypto` dependency to `build.gradle` for EncryptedSharedPreferences

### 🟡 Important (Post-deployment)

1. **Deploy Ambassador API Gateway Auth Filter**
   - Implement the `external-filter` pattern from ADR-0013
   - Build the dedicated `auth-service` that maps HTTP method+path → Keycloak resource+scope
   - This will eventually replace per-service auth middleware with a centralized solution

2. **Run Integration Tests**
   - `treetracker-wallet-app`: existing e2e tests in `packages/keycloak/tests/` need real Keycloak creds
   - `treetracker-query-api`: verify public reads work without token, `/raw-captures` rejects unauthenticated
   - `bulk-pack-transformer`: test with and without `PRIVATE_KEYCLOAK_BASE_URL` set
   - `treetracker-android`: test login/refresh/logout flow on device

3. **Publish `@treetracker/keycloak` v2.0**
   - Build and publish to npm (or configure as a git dependency)
   - So `map-config-api` and future services can use it instead of `keycloak-connect`

4. **Migrate `map-config-api` from `keycloak-connect` to `@treetracker/keycloak`**
   - Currently uses the legacy `keycloak-connect` adapter
   - Should migrate to the shared package middleware for consistency

### 🟢 Nice-to-Have (Future iterations)

1. **Fine-Grained Authorization (UMA)**
   - Configure Keycloak resources: `tree-management`, `wallet-management`, `web-map-global-setting`, `user-management`
   - Define scopes: `read`, `edit`, `delete`, `create`, `transfer`, `view`
   - Create policies binding roles to resource permissions

2. **Add Social Login / SSO**
    - Configure Keycloak identity providers (Google, GitHub, etc.)
    - Enable for admin panel and wallet web app

3. **Admin Panel Integration**
    - The admin panel (treetracker-admin-client, not in this workspace) needs `keycloak-js` adapter
    - Should use the `admin-panel` PKCE client

4. **Token Caching at Gateway Level**
    - Implement token validation caching in the auth-service to avoid per-request Keycloak calls
    - Redis-backed cache with TTL matching token expiry

5. **Monitoring & Alerting**
    - Monitor Keycloak health endpoint
    - Alert on auth failure spikes (possible credential stuffing)
    - Log authentication events for audit trail

---

## Architecture After Full Deployment

```text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────────────┐
│   Android App   │     │   Wallet Web    │     │     Admin Panel         │
│  (Keycloak via  │     │  (Next.js +     │     │   (keycloak-js PKCE)   │
│   Retrofit +    │     │  Keycloak OIDC) │     │                         │
│   AuthManager)  │     │                 │     │                         │
└────────┬────────┘     └────────┬────────┘     └───────────┬─────────────┘
         │                       │                          │
         └───────────┬───────────┴──────────────────────────┘
                     │
              ┌──────▼───────┐
              │   Ambassador  │
              │  API Gateway  │
              │  + auth-svc   │
              └──────┬───────┘
                     │  (Bearer token validated, user info forwarded)
         ┌───────────┼───────────────────────┐
         │           │                       │
    ┌────▼───┐  ┌────▼────────┐  ┌───────────▼──────────┐
    │ Query  │  │   Wallet    │  │   Map Config API     │
    │  API   │  │   App API   │  │   (keycloak-connect) │
    └────────┘  └─────────────┘  └──────────────────────┘
         │           │                       │
    ┌────▼───┐  ┌────▼────────┐              │
    │ Bulk   │  │  Functions  │              │
    │ Pack   │  │  (Knative)  │              │
    └────────┘  └─────────────┘              │
                                             │
                     ┌───────────────────────┘
                     │
              ┌──────▼───────┐
              │   Keycloak   │
              │  treetracker  │
              │    realm     │
              └──────────────┘
```

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Keycloak downtime blocks all auth | Medium | High | Health checks, failover, token caching at gateway |
| Token refresh race conditions on mobile | Low | Medium | Mutex in KeycloakAuthManager, retry logic |
| Breaking existing unauthenticated API consumers | High | High | Dev-mode bypass in bulk-pack; optional auth on query-api reads |
| Inconsistent realm config across services | Low | High | Standardized env vars, documented in keycloak-integration.md |
