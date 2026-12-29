# Auto-deploy to Cloudflare Pages Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Automatically deploy `_worker.js` to the existing Cloudflare Pages project `vpn` whenever `main` updates.

**Architecture:** A GitHub Actions workflow triggered by pushes to `main` and by successful `Upstream Sync` runs packages `_worker.js` into `dist/` and deploys it with Wrangler.

**Tech Stack:** GitHub Actions, cloudflare/wrangler-action@v4, Cloudflare Pages Direct Upload API.

**Spec:** `docs/superpowers/specs/2026-12-29-auto-deploy-cloudflare-pages-design.md`

## Global Constraints

- Account ID: `565588e5c87e086eee313b53844416a4`
- Pages project: `vpn`
- Production branch: `main`
- API token stored only in GitHub secret `CLOUDFLARE_API_TOKEN`

## Review Focus

- Missing `CLOUDFLARE_API_TOKEN` secret causes a clear auth failure.
- Upstream sync pushes with `GITHUB_TOKEN`; deploy must still run through `workflow_run`.
- Only `_worker.js` is uploaded; no repository docs/assets are exposed as static files.

---

### Task 1: Add Cloudflare Pages deploy workflow

**Files:**
- Create: `.github/workflows/deploy-pages.yml`

- [x] **Step 1: Create workflow** with push, successful `workflow_run`, and manual triggers, checkout `main`, copy `_worker.js` to `dist/`, and run `wrangler-action@v4` `pages deploy .` from `workingDirectory: dist` (avoids root `wrangler.toml` warning).
- [x] **Step 2: Validate YAML** with a YAML parser and inspect `git diff`.
