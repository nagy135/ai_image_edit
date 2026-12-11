# Deployment

Production runs on the Hetzner host. Nginx serves `https://edit.infiniter.tech`
from a read-only bind mount of `apps/web/dist`. Docker Compose runs the
self-hosted Convex backend at `http://127.0.0.1:3212`, with Nginx proxying it at
`https://convex-edit.infiniter.tech`.

Push `master` to GitHub at `nagy135/ai_image_edit`. Connect with
`ssh root@91.99.204.136` and run the deployment commands as `infiniter` with
`runuser -u infiniter -- bash -l`. The production checkout pulls from GitHub
over HTTPS. Keep its `.env` files and Docker volumes in place. Convex reads
`packages/convex-backend/.env.local`, and Vite reads the production settings
already configured in `apps/web/.env.local`.

Confirm the checkout is on `master` and review any local changes before
pulling. Compare the resulting `git rev-parse HEAD` with the published commit
before proceeding with the build and deploy.

```bash
set -euo pipefail
cd /home/infiniter/services/ai_image_edit
git status --short --branch
git pull --ff-only origin master
git rev-parse HEAD
```

Run the following on the host as `infiniter` from the same directory. Upload
Convex functions before publishing the new frontend. Keep the existing `dist`
directory mounted and retain the hashed assets referenced by open pages.

```bash
bun install --frozen-lockfile
stage=$(mktemp -d)
trap 'rm -rf -- "$stage"' EXIT
(cd apps/web && bun run build --outDir "$stage")
(cd packages/convex-backend && bun run deploy --env-file .env.local --yes --typecheck enable --codegen disable)
rsync -r --exclude=/index.html "$stage/" apps/web/dist/
index=$(mktemp apps/web/dist/.index.html.XXXXXX)
install -m 0644 "$stage/index.html" "$index"
mv -f -- "$index" apps/web/dist/index.html
```

Confirm Convex reports a successful deployment to `http://127.0.0.1:3212`.
Check the public backend and compare the public frontend files with the
artifacts built on the host.

```bash
curl -fsS --max-time 10 https://convex-edit.infiniter.tech/version
cmp apps/web/dist/index.html <(curl -fsS --max-time 10 https://edit.infiniter.tech/)
asset=$(sed -n 's/.*src="\(\/assets\/[^" ]*\.js\)".*/\1/p' apps/web/dist/index.html)
test -n "$asset"
cmp "apps/web/dist$asset" <(curl -fsS --max-time 10 "https://edit.infiniter.tech$asset")
```
