# Reading list

[Visit the site](https://reading.melbourneandrew.com). Edit `content/<slug>/metadata.json` to publish an entry. The build validates the metadata and links directly to its original publisher.

## Verify and deploy

Use Node 22.23.4 or later. Run `npm ci` and `npm run verify`. Run `npm run preview` to inspect the static build locally. Open a pull request and wait for the verification job. After merging, check out the exact `origin/main` revision in a clean worktree, repeat verification, then run `npx wrangler deploy --message="$(git rev-parse HEAD)"`. The checked-in Cloudflare configuration publishes only this site. Verify the production HTTPS page and affected links. Preserve the previous Worker version for rollback with `npx wrangler rollback <version>`.
