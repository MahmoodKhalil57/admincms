# admincms

> **Two different admin surfaces, deliberately.**
>
> - `/static-admin/` — this repo's own editors. Sveltia CMS edits the content
>   JSON and GrapesJS edits the page; both commit straight back to git, so the
>   site stays a no-build static site.
> - `/admin` — the adminCms node's panel: projects, team, forms, submissions,
>   features and settings. It is not part of this repo; it is served by the node
>   on the same hostname.

The public face of **admincms**, a control plane where a *collaborator* creates
projects — and every project runs the latest published image without anybody
deploying it. Only a **rootAdmin** can invite a collaborator or assign the role;
there is no public registration path.

**Whose infrastructure a project lands on** is the decision worth stating up
front, because all three plausible answers are wrong except one:

| | |
|---|---|
| ~~masterAdmin's account~~ | `admincms-master` — never. No key of master's is involved in a project. |
| ~~the collaborator's own account~~ | They connect nothing and hold no keys. |
| ~~the created project's own rootAdmin~~ | That account is seeded *inside* layer 3; it owns nothing at layer 2. |
| **this node's rootAdmin** | ✅ The rootAdmin of admin.saastemly.com connects Cloudflare once, and every collaborator's project is built there, on that bill. |

That is why `infra_connections` is `uniqueIndex` on `provider` alone — there is
exactly **one** connection per node, and it is the root admin's. A collaborator
never receives `infra:connect`.

Pure HTML and CSS — no build step, no dependencies to install, and the page
reads complete with JavaScript turned off. JS only adds motion and live
niceties. Two editors commit straight back to this repository, and a commit on
`master` is a deploy:

- **[Sveltia CMS](https://sveltiacms.app/)** (`/static-admin/`) edits _data_: the
  project pieces, the steps, questions, footer links, the announcement bar,
  settings, and the forms declaration.
- **The visual builder** (`/static-admin/builder.html`,
  [GrapesJS](https://grapesjs.com/)) edits _the page itself_ — words, layout,
  cosmetics — and exports plain HTML and CSS.

## Where the backend lives

This repo has **no server of its own**. It talks to an adminCms node over the
node's own API, configured in `.mcp.json` (gitignored — it holds a live key):

```
https://admin.saastemly.com/api/mcp
```

**Do not add a server here, and do not fork the node.** If something is missing
or broken on the backend, raise an issue on
[MahmoodKhalil57/admin-cms-node-template](https://github.com/MahmoodKhalil57/admin-cms-node-template)
so it lands in the base image every node — including this one — runs.

## Layout

```
index.html (+ <slug>.html)  the pages — complete HTML, exported by the builder
assets/css/styles.css       hand-written styling (the design system)
assets/css/page.css         styling authored in the visual builder
assets/js/render.js         the JSON -> HTML renderers (shared: page + builder)
assets/js/main.js           runtime enhancement: refresh data, wire forms, motion
content/pages/<slug>.json   one entry per page             -> CMS "Pages"
content/symbols/<id>.json   one entry per reusable element -> CMS "Symbols"
content/pages.json          baked manifest of the pages (builder artifact)
content/symbols.json        baked manifest of the symbols (builder artifact)
content/page.grapes.json    the builder's project file — every page's drawing
content/blocks.grapes.json  designer-saved starter blocks
content/site.json           announcement, contact, backend -> CMS "Settings"
content/stack.json          what a project is given        -> CMS "Content"
content/steps.json          how a project is made          -> CMS "Content"
content/questions.json      the FAQ                        -> CMS "Content"
admin-cms.json              the forms this site expects its node to serve
media/uploads/              images uploaded through the CMS
static-admin/index.html     loads Sveltia CMS from a CDN — the dashboard
static-admin/config.yml     the content model
static-admin/builder.html   loads GrapesJS from a CDN
static-admin/builder.js     the whole builder integration
static-admin/preview.js     live preview inside the CMS
static-admin/shell.js       puts the builder inside the dashboard
```

## The design

The page is a **spec plate**: the printed sheet bolted to a machine. Warm paper
stock, hairline rules, numbered sections, monospace annotations, and oxide-red
registration marks. [Fraunces](https://fonts.google.com/specimen/Fraunces) for
display, [Spline Sans Mono](https://fonts.google.com/specimen/Spline+Sans+Mono)
for anything that is data, and
[Familjen Grotesk](https://fonts.google.com/specimen/Familjen+Grotesk) for
prose. Light by default, dark when the visitor's system asks for it.

Every class the runtime creates or looks for lives in `assets/css/styles.css`,
which is hand-written. `page.css` is the builder's and is overwritten on save.

## Pages and access

| page | who it is for | sent to |
|---|---|---|
| `index` | anyone | — |
| `contact` | anyone | — |
| `account` | signed in | `login` |
| `login` | signed out | `account` |
| `signup` | signed out | `account` |

`signup` does not register anybody: it explains that accounts arrive by
invitation and points at the request form. The node's sign-up endpoint is
disabled rather than hidden.

## A note on the builder

The builder exports **every declared page** on save. A page it has no drawing
for is seeded from the file the site is currently serving
(`loadPageSeeds` in `builder.js`), so saving one page does not blank the
hand-written ones. A page declared in Sveltia but never exported has no seed and
starts empty, which is correct — there is nothing to lose.
