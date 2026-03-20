# liquidprimitives

Scroll-driven landing page: **SvelteKit 5**, **Tailwind CSS v4**, **Cloudflare Pages**.

MIT licensed. Replace copy, hero video, and `wrangler.jsonc` → `name` with your own.

## Dev

```sh
bun install
bunx svelte-kit sync
bun run dev
```

## Build

```sh
bun run build
```

## Configuration

| What | Where |
|------|--------|
| Cloudflare Pages project name | `wrangler.jsonc` → `name` (must match an existing or new Pages project) |
| Hero video | Bundled at `static/hero-background.mp4`; optional `PUBLIC_VIDEO_URL` in `.env` overrides |
| Multi-account Cloudflare | `CLOUDFLARE_ACCOUNT_ID` in `.env` or shell |

## Deploy (Pages)

Output directory is `.svelte-kit/cloudflare` via `pages_build_output_dir` in `wrangler.jsonc`.

Create the Pages project once (use the same name as in `wrangler.jsonc`):

```sh
wrangler pages project create <name-from-wrangler> --production-branch=main
```

Then:

```sh
bun run deploy
```

If the API returns **504** / timeout, retry (usually transient).

## Preview production build locally

```sh
bun run build && bun run preview
```

After a build, Workers-runtime parity: `wrangler pages dev .svelte-kit/cloudflare`.

## License

MIT — see [LICENSE](./LICENSE).
