# Auto-deploy to Cloudflare Pages — Design

## Intent

The `vpn` Cloudflare Pages project is currently deployed manually (Direct Upload). Make every update to `main` deploy automatically, including updates synced from upstream `cmliu/edgetunnel`.

## Approaches

- **GitHub Actions + Wrangler (chosen):** keep the existing `vpn` Direct Upload project and deploy to it from CI. Preserves env vars, KV binding and custom domain.
- **Dashboard Git integration:** not possible for an existing Direct Upload project without creating a new project.
- **New Git-integrated project:** requires deleting/recreating the project and reattaching domains/bindings.

## Design

- Add `.github/workflows/deploy-pages.yml`.
- Trigger on pushes to `main`, on successful completion of `Upstream Sync`, and manual dispatch.
- Sync workflow pushes with `GITHUB_TOKEN`, which does not trigger `push` workflows, so `workflow_run` covers upstream syncs.
- Checkout `main`, copy `_worker.js` into `dist/`, deploy with `cloudflare/wrangler-action@v4`:
  `pages deploy dist --project-name=vpn --branch=main --commit-dirty=true`.
- Account ID `565588e5c87e086eee313b53844416a4` is embedded in the workflow.
- Requires repository secret `CLOUDFLARE_API_TOKEN` with Cloudflare Pages edit permission.
