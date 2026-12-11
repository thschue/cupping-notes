# cupping-notes

Tasting notes for every cup BeanScale roasts

https://cupping-notes.i.learncloudnative.eu

## Development

```bash
go test ./...
docker build -t cupping-notes .
docker run --rm -p 8080:8080 cupping-notes
```

Open http://localhost:8080.

## Authentication

The page logs people in with Keycloak (realm `beanscale`, client `cupping-notes`) in the browser,
using the Authorization Code flow with PKCE. The service verifies the access token's signature
offline against the realm's public key; it never calls Keycloak.

The `WebApplication` sets `OIDC_ISSUER` and `OIDC_PUBLIC_KEY`, `deploy/serviceidentity.yaml`
creates the public Keycloak client.

## Deployment

`deploy/` is synced by Argo CD into the namespace `cupping-notes` (Application in the GitOps repo).
CI pushes `ghcr.io/thschue/cupping-notes:main` on every push to `main`;
release-please creates release PRs, and every release adds an image tagged with its version.
