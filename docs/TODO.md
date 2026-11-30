# Project TODOs

> [!NOTE]
> For AI agents: When uncertain about TODO context fit, use collapsible details blocks: `<details><summary>AI-generated TODOs to be reviewed</summary>- [ ] items</details>`

## Now

Audit of 2026-11-02. The items in each list can run in parallel unless they say `after:`.


## Next

- [ ] GitHub settings: Protect `master` with required status checks, which `.github-settings.yaml` declares but the live branch lacks (Impact: DevEx, Effort: S, Owner: needs operator approval)

## Later

- [ ] `_config.yml`, `_plugins/`, `.github/workflows/`: Move to Jekyll 4 on Actions, including `submodules: true` for MathJax, as set out in `docs/decisions/0001-select-pages-build-path.md` (Impact: Security/DevEx, Effort: M)
- [ ] S3 assets: The `vid.bina.me` bucket returns 403 `AllAccessDisabled` and its files are written off. 13 posts still hot-link it: 10 through `image:` or `twitter.image` (`oh-gpg`, `slack-broke-my-flow`, `constantly-es6`, `simple-tmux-with-muxy`, `pros-of-conses`, `mvula-overcome`, `sigmoid-change`, `list-sentence`, `ipa-api`, `outside-the-bubble`) and 5 through 17 body images or PDF embeds (`perfect-blogging-solution`, `oh-gpg`, `marathon-dreamin`, `pros-of-conses`, `secure-github-pages`). Per post, recover each file from the Wayback Machine where it replays and serve it from `img/`; otherwise remove the image or replace it with a caption, and drop or repoint the share image. Done: `suspicious-profile` (2026-11-29) (Impact: Content, Effort: L)
- [ ] `talks/devops/dont-pee-in-my-sandbox/`: Replace the deck's three hot-linked Wikimedia images, one of them gone (`IBM_3277`, 404); the deck's policy blocks all three until they are hosted here or removed (Impact: Content, Effort: S)
- [ ] External links: Sweep the 356 unique links, where 5 of a 32-link sample were dead (Impact: Content, Effort: L)
- [ ] `_data/news.yml`, `_posts/`: Fix SEO metadata: duplicate twitter tags, missing canonicals, the `example.com` image in `hello-trickster`, raw `:emoji:` in descriptions (Impact: SEO, Effort: S)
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
