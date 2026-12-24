# Project TODOs

> [!NOTE]
> For AI agents: When uncertain about TODO context fit, use collapsible details blocks: `<details><summary>AI-generated TODOs to be reviewed</summary>- [ ] items</details>`

## Now

Audit of 2026-11-02. The items in each list can run in parallel unless they say `after:`.


## Next

## Later

- [ ] `_config.yml`, `_plugins/`, `.github/workflows/`: Move to Jekyll 4 on Actions, including `submodules: true` for MathJax, as set out in `docs/decisions/0001-select-pages-build-path.md` (Impact: Security/DevEx, Effort: M)
- [ ] External links: Sweep the 356 unique links, where 5 of a 32-link sample were dead (Impact: Content, Effort: L)
- [ ] Emoji: Add the missing `:facepalm:` and `:thinking:` images (Impact: UX, Effort: S)
- [ ] `images/`, `fonts/`: Trim about 746 unused emoji PNGs, unused Montserrat Alternates fonts and `fonts/entypo.zip` (Impact: Performance, Effort: S)
- [ ] `vendor/`, `js/`: Audit browser-side code that Dependabot cannot see: emojify 0.9.5, `impress.js`, the 66 MB MathJax 2.7.1 submodule (Impact: Security, Effort: M)

## Review for copyright or privacy

Each asset needs a keep or remove decision from the operator. Removing one from the site is easy, but it stays in git history and on GitHub unless history is rewritten. Keep personal details out of this public file: describe what to look for and link to it.

- [ ] [`smjp_jeppesen_20120817.pdf`](https://github.com/vidbina/vidbina.github.io/blob/master/resources/aviation/approach_plates/smjp_jeppesen_20120817.pdf): Check whether this Jeppesen chart may be republished (Impact: Copyright, Effort: S, Owner: operator)
- [ ] [`eham_aip_rwy09_20130919.pdf`](https://github.com/vidbina/vidbina.github.io/blob/master/resources/aviation/departure_charts/eham_aip_rwy09_20130919.pdf): Check the terms for republishing this AIP chart, which is also out of date for navigation (Impact: Copyright, Effort: S, Owner: operator)
- [ ] [`ops-collage-042014.jpg`](https://github.com/vidbina/vidbina.github.io/blob/master/resources/startup/laundr/ops-collage-042014.jpg): Review the identifiable people and the handwritten customer name, used by [the Laundr post](https://github.com/vidbina/vidbina.github.io/blob/master/_posts/2014-04-11-animating-laundr.markdown#L90) (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`orgeon-home-042014.jpg`](https://github.com/vidbina/vidbina.github.io/blob/master/resources/startup/laundr/orgeon-home-042014.jpg): Check whether the portrait and name in this app mockup are a real person's (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`personalintro.png`](https://github.com/vidbina/vidbina.github.io/blob/master/resources/startup/africa/personalintro.png): Review the personal details in this sketch, used by [the Africa post](https://github.com/vidbina/vidbina.github.io/blob/master/_posts/2014-9-29-coming-to-africa.markdown#L218) (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`resume/index.html`](https://github.com/vidbina/vidbina.github.io/blob/master/resume/index.html#L15): Review the personal details on the public resume page (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`_data/experience.yml:207`](https://github.com/vidbina/vidbina.github.io/blob/master/_data/experience.yml#L207): Review this `public: false` entry, which is readable in the public repo (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`_data/experience.yml:264`](https://github.com/vidbina/vidbina.github.io/blob/master/_data/experience.yml#L264): Review this `public: false` entry, which is readable in the public repo (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`_data/experience.yml:356`](https://github.com/vidbina/vidbina.github.io/blob/master/_data/experience.yml#L356): Review this `public: false` entry, which is readable in the public repo (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`_data/experience.yml:400`](https://github.com/vidbina/vidbina.github.io/blob/master/_data/experience.yml#L400): Review this `public: false` entry, which is readable in the public repo (Impact: Privacy, Effort: S, Owner: operator)
- [ ] [`_drafts/`](https://github.com/vidbina/vidbina.github.io/tree/master/_drafts): Review the 25 unpublished drafts, which are public on GitHub but not on the site (Impact: Privacy, Effort: M, Owner: operator)

## Completed

- [x] `talks/devops/dont-pee-in-my-sandbox/`: Stop hot-linking the deck's three Wikimedia images, which its policy blocked. The IBM 704 and IBM 360/85 photos are public domain and now served next to the deck, with a credit line. `IBM_3277_Display.jpg` was deleted from Commons, so its slide now shows a text link to the IBM 3270 article. The policy is unchanged (Impact: Content, Effort: S, Completed: 2026-12-23)
- [x] SEO metadata: Drop the repeated `twitter:site`, `twitter:creator` and `twitter:image` tags from every page, add a canonical link to every page on the default layout, drop the `example.com` image and the image-less large card from `hello-trickster`, and strip raw `:emoji:` codes and `<code>` markup from `og:description` (the index still shows the emoji). Descriptions holding a `"` no longer end the tag early. `_data/news.yml` had no metadata issue (Impact: SEO, Effort: S, Completed: 2026-12-23)
- [x] GitHub settings: Protect `master` with the five required status checks that `.github-settings.yaml` lists, including the new Pages build check in `check-embeds.yaml`, with `enforce_admins` on so admins can't merge past a red check either (Impact: DevEx, Effort: S, Completed: 2026-12-23)
- [x] S3 assets: Stop every post hot-linking the dead `vid.bina.me` bucket (403 `AllAccessDisabled`). The Wayback Machine had 5 of the files: the office photo in `suspicious-profile` and the 4 Mesos screenshots in `marathon-dreamin`, now served from `img/`. The rest were never archived: 15 body images are removed (4 in `suspicious-profile`, 11 across `perfect-blogging-solution`, `oh-gpg`, `pros-of-conses` and `secure-github-pages`), the 2 Erlang specification PDFs in `pros-of-conses` are replaced by a note, and 10 share images are dropped (Impact: Content, Effort: L, Completed: 2026-12-07)
- [x] domcheck: Check the feed in CI with `check-embeds.py`, and add `.github/scripts/domcheck`, a read-only wrapper that agent seats can allow-list instead of `python3` (Impact: Security/DevEx, Effort: S, Completed: 2026-11-26)
- [x] `_config.yml`: Remove the `jemoji` entry, which Jekyll never loaded because `gems:` is also set (Impact: DevEx, Effort: S, Completed: 2026-11-26)
- [x] `_posts/`: List the categories of 8 posts under `categories:`, so the feed shows one term per category and every URL stays the same (Impact: SEO, Effort: S, Completed: 2026-11-26)
- [x] Feed: Serve `/feed.xml` with excerpts only, so feed readers never get gated embeds (Impact: UX, Effort: S, Completed: 2026-11-25)
- [x] Embeds: Gate every third-party embed behind consent, block the rest with a Content-Security-Policy, check it in CI and update the notice in `imprint/index.html`, per `docs/embed-rollout.md` (Impact: Legal, Effort: M, Completed: 2026-11-24)
- [x] `js/emoji-cdn.js`: Drop the script that pointed the NYC deck's emoji at the dead `www.tortue.me` (Impact: Content, Effort: S, Completed: 2026-11-24)
- [x] Other dead images: Use the 500px Abell 2744 thumbnail and replace the dead cinemablend image with a link (Impact: Content, Effort: S, Completed: 2026-11-24)
- [x] Giphy embeds: Restore the 14 of 19 whose embed pages return 404, as gated GIFs (Impact: Content, Effort: M, Completed: 2026-11-24)
- [x] `_posts/`: Render Markdown inside the 51 note blocks, 32 of which showed raw links and code (Impact: Content, Effort: S, Completed: 2026-11-24)
- [x] Mixed content: Move the `http://` asset references to https in posts and talks (Impact: Availability, Effort: S, Completed: 2026-11-04)
- [x] `_includes/emojify.html`: Drop the 5.4 MB emoji sprite stylesheets, which no rendered emoji used (Impact: Performance, Effort: S, Completed: 2026-11-04)
- [x] `_config.yml`: Exclude repo tooling and MathJax docs and tests from the site and sitemap (Impact: Security, Effort: S, Completed: 2026-11-04)
- [x] `_layouts/default.html`: Restore footer social icons as inline SVG (Impact: UX, Effort: S, Completed: 2026-11-04)
- [x] `_includes/function_plot.html`: Vendor function-plot to replace the dead `wzrd.in` bundle (Impact: Content, Effort: S, Completed: 2026-11-04)
- [x] Local links: Fix the scheme-less links, `_data/news.yml`, the talks favicons and `/svg/head.svg` (Impact: UX, Effort: S, Completed: 2026-11-04)
- [x] `docs/decisions/0001-select-pages-build-path.md`: Decide on the build path (Impact: DevEx, Effort: S, Completed: 2026-11-02)
- [x] `README.md`, `AGENTS.md`, `Makefile`, `Rakefile`: Replace the Ruby 2.4, Docker and rsync instructions (Impact: DevEx, Effort: S, Completed: 2026-11-02)
- [x] GitHub PRs: Close the stale Dependabot PRs (Impact: Security, Effort: S, Completed: 2026-11-02)
- [x] `imprint/index.html`: Add an imprint and privacy notice linked from every page (Impact: Legal, Effort: S, Completed: 2026-11-02)
- [x] `_layouts/default.html`, `_includes/emojify.html`, `css/main.scss`: Drop hardcoded asset URLs (Impact: Availability, Effort: S, Completed: 2026-11-02)
- [x] `index.html:38`: Fix the Previous link (Impact: UX, Effort: S, Completed: 2026-11-02)
- [x] Site: Audit outage, toolchain, content and CI (Impact: Availability, Effort: S, Completed: 2026-11-02)
- [x] Namecheap DNS: Delete the two A records on `vid.bina.me` and keep the CNAME (Impact: Availability, Effort: S, Completed: 2026-11-02)
- [x] GitHub Pages: Issue the certificate and enforce HTTPS (Impact: Availability, Effort: S, Completed: 2026-11-02)
- [x] GitHub settings: Apply the squash-only merge settings from `.github-settings.yaml` (Impact: DevEx, Effort: S, Completed: 2026-11-02)

## Never

- [ ] ~~Merge [PR #14 (Codex Jekyll 4.4 draft)](https://github.com/vidbina/vidbina.github.io/pull/14) as the upgrade~~ -> Its build fails, and it has no deploy path (Reason: See `docs/decisions/0001-select-pages-build-path.md`, Date: 2026-11-02)

---

<details>
<summary>📋 Usage & Guidelines</summary>

**Purpose:** Repository-specific task scratchpad outside formal ticketing (Linear)

**Use for:**

- Technical debt discovered during development
- "Gotchas" and improvement opportunities
- Repository-specific setup/tooling issues
- Refactoring opportunities

**Format:** `file/path.ts: Brief description (Impact: Performance/Security/DevEx, Effort: S/M/L)`

**Examples:**

- `src/api/users.ts: N+1 query causing slow dashboard loads (Impact: Performance, Effort: M)`
- `README.md: Missing Redis setup steps (Impact: DevEx, Effort: S)`
- `~~Real-time chat~~ -> Polling sufficient for now (Reason: Complexity vs value, Date: 2024-01-15)`

**Workflow:**

1. Add items during development (low friction)
2. Weekly review to evaluate Linear promotion
3. Monthly archival of old Completed/Never items to `TODO.ARCHIVE.md`

</details>
