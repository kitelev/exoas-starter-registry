# exoas-starter-registry

Exocortex **starter AssetSpace registry** — the onboarding entry point for a new
vault (RFC 5aa2a73a, floor={exo} + 3-step onboarding).

Contains, under `starter-registry/`:

- **7 `exo__AssetSpace` declarations** (`_source` + `_namespace`) for the starter
  members: `exo`, `exocmd`, `ems`, `ems-commands`, `period`, `period-commands`, `person`.
- **1 `exo__Profile`** (`starter`) whose `exo__Profile_includes` lists those seven.

## 3-step onboarding

1. **Bootstrap vault** → `exoas-exo` (and optionally `exoas-exocmd`).
2. **Add assetspace by URL** → `https://github.com/kitelev/exoas-starter-registry`.
3. **Apply profile** → `starter` — materializes the seven members above.
   `shared-identities` is **not** pulled (TS-floor is `{exo}`).

All member repositories are public, so no GitHub token is required.
