# Stephen Duncan Jr.

This is a Jekyll site. New technical posts are written locally in Markdown and
published by committing and pushing to `main`.

## Toolchain

[mise](https://mise.jdx.dev) pins Ruby and the lint tools in `mise.toml`, the
single version source for local work and CI (the Gemfile reads its Ruby version
from there). Install them, the locked gems, and the git hooks with:

```sh
mise run setup
```

[hk](https://hk.jdx.dev) runs the linters in `hk.pkl` on commit, and a secret
scan and the full site check on push. The linters cover the scripts, plugins,
templates, styles and CI config, not post content. Run them by hand with `hk check --all`, or apply
automatic fixes with `hk fix --all`.

## Tasks

Everyday commands are mise tasks defined in `mise.toml`; `mise tasks` lists
them. Arguments after `--` go on to the underlying command, for example
`mise run serve -- --port 4001`. CI runs the same tasks.

| Task | What it does |
| --- | --- |
| `mise run setup` | Install tools, gems and git hooks (once after cloning) |
| `mise run serve` | Preview the site with drafts and live reload |
| `mise run build` | Build the production site into `_site` |
| `mise run check-site` | Production build plus URL-compatibility checks |
| `mise run check` | Everything CI verifies: lock check, hk validate and check, and `check-site` |
| `mise run new-post "Title"` | Create a draft from a title |
| `mise run publish-post slug` | Move a draft into `_posts/` with a publication date |

## Authoring a post

Create a draft from a title. The command makes a conservative stable slug,
will not overwrite a draft, and also refuses a slug already used by a published
post:

```sh
mise run new-post "A durable title"
```

Edit the resulting `_drafts/a-durable-title.md`. Add a concise `description`
before publishing; the generated permalink is intentionally stable. Fenced
code blocks can name a language and are highlighted with Rouge:

````markdown
```ruby
puts "Hello, world!"
```
````

Preview the site, including drafts, at the local address Jekyll prints:

```sh
mise run serve
```

When the draft is ready, publish it using its slug. This adds a timezone-aware
publication date, moves it into `_posts/`, and preserves the explicit
`/posts/<slug>/` permalink:

```sh
mise run publish-post a-durable-title
```

The published front matter schema is:

```yaml
layout: post
title: A durable title
date: 2026-08-21 09:00:00 -0700
description: A concise summary for the homepage and link metadata.
era: current
permalink: /posts/a-durable-title/
```

Tags are optional. Check the production build and compatibility rules before
committing, then publish by pushing the owned blog version to `main`:

```sh
mise run check
git add _posts README.md
git commit -m "Publish a durable title"
git push origin main
```

To correct a published post, edit its Markdown file in `_posts/`, preview and
run `mise run check` again. Keep its `permalink`
unchanged—even when its title changes—so existing links continue to work. Do
not automate or publish a LinkedIn adaptation before or instead of the owned
blog version.

## Author checklist

1. Title and description accurately describe the post.
2. The permalink is intentional and stable.
3. Code fences name the language where useful.
4. Links and local media work in preview.
5. No secret, credential, private URL, or sensitive screenshot is present.
6. The production build and site check pass.
7. Publish the owned blog version before or alongside any LinkedIn adaptation.
