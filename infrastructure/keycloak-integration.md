# Greenstand Keycloak Integration Guide

## Overview

All Greenstand microservices authenticate via a **single Keycloak instance** using the shared realm `treetracker`, hosted at `https://dev-k8s.treetracker.org/keycloak/`.

## Architecture

```text
┌─────────────┐     ┌──────────────┐     ┌──────────────────┐
│  Web/Mobile  │────▶│  API Gateway  │────▶│  Microservices   │
│   Clients    │     │ (Ambassador)  │     │  (Node/NestJS)   │
└─────────────┘     └──────┬───────┘     └──────────────────┘
                           │
                    ┌──────▼───────┐
                    │   Keycloak   │
                    │  (treetracker │
                    │    realm)    │
                    └──────────────┘
```

## Keycloak Realm: `treetracker`

### Clients

| Client ID        | Type          | Used By                                              |
|------------------|---------------|------------------------------------------------------|
| `wallet-web`     | Public (PKCE) | Wallet web app (Next.js)                             |
| `wallet-mobile`  | Public (PKCE) | React Native / Android wallet                        |
| `map-config-api` | Confidential  | Map configuration API                                |
| `admin-panel`    | Public (PKCE) | Admin panel SPA                                      |
| `api-services`   | Confidential  | Backend-to-backend (bulk-pack, functions, query-api) |

### Realm Roles

| Role               | Description                                    |
|--------------------|------------------------------------------------|
| `admin`            | Full system administration                     |
| `org-manager`      | Manages an organization's trees and planters   |
| `web-map-manager`  | Can edit web map configuration                 |
| `planter`          | Tree planting user (mobile app)                |
| `viewer`           | Read-only access to public data                |

### Resources & Scopes (for fine-grained authorization)

| Resource                 | Scopes                       |
|--------------------------|------------------------------|
| `tree-management`        | `read`, `edit`, `delete`     |
| `wallet-management`      | `create`, `transfer`, `view` |
| `web-map-global-setting` | `view`, `edit`               |
| `user-management`        | `create`, `view`, `delete`   |

## Standard Environment Variables

All services use this naming convention:

```shell
PRIVATE_KEYCLOAK_BASE_URL=https://dev-k8s.treetracker.org/keycloak
PRIVATE_KEYCLOAK_REALM=treetracker
PRIVATE_KEYCLOAK_CLIENT_ID=<service-specific-client-id>
PRIVATE_KEYCLOAK_CLIENT_SECRET=<service-specific-secret>
```

## Using `@treetracker/keycloak` Package

### Installation

```bash
yarn add @treetracker/keycloak
# or as a workspace dependency in the monorepo
```

### Token Operations

```typescript
import {
  fetchTokenFromKeycloak,   // admin/service token (client credentials)
  loginUser,                 // user login (password grant)
  refreshToken,              // refresh access token
  logoutUser,                // invalidate session
  verifyTokenOnline,         // validate token via userinfo
  introspectToken,           // validate token via introspection
  createUser,                // create Keycloak user
  deleteAccountFromKeycloak, // delete Keycloak user
} from '@treetracker/keycloak';
```

### Express Middleware

```typescript
import {
  keycloakAuth,
  requireRealmRole,
  requireResourceRole,
} from '@treetracker/keycloak';

const app = express();

// Protect all routes — validates Bearer token, sets req.user
app.use(keycloakAuth());

// Public routes — use optional: true
app.get('/public', keycloakAuth({ optional: true }), handler);

// Role-based protection
app.post('/config', requireRealmRole('web-map-manager'), handler);
app.delete('/users/:id', requireRealmRole('admin'), handler);

// Resource role protection
app.put('/trees/:id', requireResourceRole('api-services', 'tree-editor'), handler);
```

### Verification Strategies

| Strategy      | Speed  | Revocation Check | Needs Secret |
|---------------|--------|------------------|--------------|
| `online`      | Slow   | Yes              | No           |
| `introspect`  | Medium | Yes              | Yes          |
| `decode-only` | Fast   | No               | No           |

```typescript
// Choose strategy per use case
app.use(keycloakAuth({ strategy: 'online' }));       // default, safest
app.use(keycloakAuth({ strategy: 'introspect' }));   // confidential clients
app.use(keycloakAuth({ strategy: 'decode-only' }));  // high-throughput reads
```

## Per-Service Integration Status

| Service | Status | Notes |
| --- | --- | --- |
| treetracker-wallet-app | Complete | Full integration via @treetracker/keycloak package |
| map-config-api | Complete | keycloak-connect middleware activated, realm aligned to treetracker |
| treetracker-query-api | Complete | Custom keycloakAuth middleware added; public reads, protected writes |
| bulk-pack-transformer | Complete | keycloakAuth middleware on all POST/PUT routes; dev-mode bypass |
| treetracker-functions | Complete | Shared keycloakAuth.js helper for Knative functions |
| treetracker-android | Complete | KeycloakAuthManager + KeycloakAuthInterceptor via Retrofit/OkHttp |
| Greenstand-Website | N/A | Public site, no auth needed |
| treetracker-web-map-core | N/A | Public map rendering, no auth needed |

## Adding Keycloak to a New Node.js Service

1. Add dependency: `yarn add @treetracker/keycloak`
2. Set environment variables (see above)
3. Add middleware:

```typescript
import express from 'express';
import { keycloakAuth, requireRealmRole } from '@treetracker/keycloak';

const app = express();
app.use(express.json());

// Protect all routes
app.use(keycloakAuth());

// Or protect specific routes
app.post('/admin-action', requireRealmRole('admin'), handler);
```

1. For service-to-service calls, obtain a token:

```typescript
import { fetchTokenFromKeycloak } from '@treetracker/keycloak';

const { access_token } = await fetchTokenFromKeycloak();
await fetch('https://other-service/api', {
  headers: { Authorization: `Bearer ${access_token}` },
});
```
