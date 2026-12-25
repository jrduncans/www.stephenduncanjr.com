# Stephen Duncan Jr.

This site is built with [Hugo](https://gohugo.io). New technical posts are written locally in Markdown and
published by committing and pushing to `main`.

## Toolchain

[mise](https://mise.jdx.dev) pins Hugo, Node.js (for Cloudflare's deploy tool,
Wrangler) and the lint tools in `mise.toml`, the
single version source for local work and CI. Install them and the git hooks
with:

```sh
mise run setup
```

[hk](https://hk.jdx.dev) runs the linters in `hk.pkl` on commit, and a secret
scan and the full site check on push. The linters cover the scripts,
templates, styles and CI config, not post content. Run them by hand with `hk check --all`, or apply
automatic fixes with `hk fix --all`.

## Tasks

Everyday commands are mise tasks defined in `mise.toml`; `mise tasks` lists
them. Arguments after `--` go on to the underlying command, for example
`mise run serve -- --port 4001`. CI runs the same tasks.

| Task | What it does |
| --- | --- |
| `mise run setup` | Install tools, Wrangler and git hooks (once after cloning) |
| `mise run serve` | Preview the site with drafts and live reload |
| `mise run serve-cloudflare` | Build, then serve with Cloudflare's headers and redirects |
| `mise run build` | Build the production site into `public` |
| `mise run check-site` | Production build plus address, link and content checks |
| `mise run check` | Everything CI verifies: lock check, hk validate and check, and `check-site` |
| `mise run new-post "Title"` | Create a draft from a title |
| `mise run publish-post slug` | Give a draft its publication date and stop it being a draft |

## Layout

| Path | What it holds |
| --- | --- |
| `content/posts/` | Current posts. The file name is the address: `/posts/<name>/` |
| `content/archive/<year>/<month>/` | Posts from the previous site, at `/<year>/<month>/<name>/` |
| `content/writing/` and `content/*` | Other pages from the previous site |
| `layouts/` | Templates |
| `assets/css/` | Styles, joined into `/css/default.css` |
| `static/` | Files copied to the site unchanged |
| `test/fixtures/` | Addresses that must keep a page, and links already dead before the checks existed |

The home page and feed show only `content/posts/`. Everything else is marked
`noindex` for search engines and left out of `/sitemap.xml`. The previous
site's `.html` addresses became directories: `/2002/03/testing.html` is now
`/2002/03/testing/`.

`static/_headers` and `static/_redirects` set the response headers and
redirects Cloudflare applies. `hugo server` ignores them; `mise run
serve-cloudflare` applies them.

## Deploy

Pushing to `main` deploys through Workers Builds (Cloudflare's GitHub
integration), and pull requests get a preview address. No Cloudflare API token
is stored in GitHub. Its settings are in the Cloudflare dashboard:

| Setting | Value |
| --- | --- |
| Build command | `bin/cloudflare-build` |
| Deploy command | `npx wrangler deploy` |
| Preview command | `npx wrangler preview` |

The build command installs the Hugo release in `mise.lock`, builds the site and
runs the site checks, so a failed check stops the deploy.
[wrangler.jsonc](wrangler.jsonc) configures the Worker and its domain,
`www.stephenduncanjr.com`. The redirect from `stephenduncanjr.com` and the
domain's other DNS records are in
[cloudflare-infrastructure](https://github.com/jrduncans/cloudflare-infrastructure).

## Authoring a post

Create a draft from a title. The command makes the file name, and so the
address, from the title. It won't overwrite a post:

```sh
mise run new-post "A durable title"
```

Edit the resulting `content/posts/a-durable-title.md` and add a concise
`description`. Fenced code blocks can name a language to be highlighted:

````markdown
```ruby
puts "Hello, world!"
```
````

Preview the site, including drafts, at the address Hugo prints:

```sh
mise run serve
```

When the draft is ready, publish it using its file name. This replaces
`draft: true` with the publication date:

```sh
mise run publish-post a-durable-title
```

The front matter is then:

```yaml
title: 'A durable title'
description: 'A concise summary for link previews.'
date: '2026-08-21 09:00:00 -0700'
```

The build fails if a published post lacks any of these. Tags are optional.
Check the site before committing, then publish by pushing to `main`:

```sh
mise run check
git add content/posts
git commit -m "Publish a durable title"
git push origin main
```

To correct a published post, edit its file, preview it and run `mise run check`
again. Keep the file name, even when the title changes, so existing links
continue to work. Do not automate or publish a LinkedIn adaptation before or
instead of the owned blog version.

## Author checklist

1. Title and description accurately describe the post.
2. The file name, which sets the address, is intentional and stable.
3. Code fences name the language where useful.
4. Links and local media work in preview.
5. No secret, credential, private URL, or sensitive screenshot is present.
6. The production build and site check pass.
7. Publish the owned blog version before or alongside any LinkedIn adaptation.
