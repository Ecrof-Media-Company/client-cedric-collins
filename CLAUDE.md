# CLAUDE.md: Cedric Collins law office site

**Owner:** Toure Young, Ecrof Media. **Client:** Law Office of Cedric P. Collins, LLC (attorney Cedric P. Collins). **Repo:** `Ecrof-Media-Company/client-cedric-collins`. **Branch that ships:** `main`.

Read this before you edit. Work on a branch, open a pull request, and stop. Toure merges.

## What this is

A static website for a divorce, child custody, and family law practice serving Columbus, Pickerington, and Central Ohio. The pages name the public site as `https://www.cedriccollinslaw.com/`. There is no app server, no database, and nothing to install.

The site offers a free consultation. Keep that wording. Do not invent reviews, fees, win rates, or case results. Use only facts already on the pages, such as the Ohio Bar in November 2012 and Guardian ad Litem work in Franklin, Fairfield, and Licking Counties.

## Two copies. Keep them apart

**Root** (`index.html`, `about.html`, `divorce.html`, `child-custody.html`, `contact.html`, plus `styles.css` and `shared.js`) is the older site. Its `robots` tag allows indexing. Phone: (740) 880-8510. Office: 38 East Columbus St., Suite 201, Pickerington, OH 43147. Colors are bone, forest, and brass.

**`preview-colors/`** is the newer site. Every page there is `noindex`. It adds city pages, resources, articles, privacy, terms, the free consultation page, and an intake preview. Phone: (614) 408-5608. Email: cedric@cedriccollinslaw.com. Mail: P.O. Box 108, Reynoldsburg, OH 43068. Those pages say there is no walk-in office, hours are Monday to Friday 9am to 5pm, and consults are by phone or video. Colors are wine `#490b1a`, navy `#142841`, slate `#798da6`, and cream `#e5ded2`.

A later commit calls the `preview-colors` contact info confirmed and leaves the root pages as they were. If a task does not name a folder, ask Toure before you edit. Never copy a phone number or address from one folder into the other.

## Stack and how to run it

Pages are HTML and CSS. `shared.js` only reveals sections on scroll. Fonts are Newsreader and Hanken Grotesk from Google Fonts.

From the repo root:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/` for the root site and `http://localhost:8000/preview-colors/` for the newer site. Check a wide screen and a phone width around 375px.

Python 3 builds the shared header and footer, city pages, articles, service pages, privacy, and terms. Run it from inside `preview-colors`, not from the repo root:

```bash
cd preview-colors
python3 ../scripts/build_pages.py
```

The script reads and writes the folder you are in. Running it from the repo root would change the older site. Edit `scripts/build_pages.py`, `scripts/legal.py`, or `scripts/services.py` when the change belongs in the header, footer, or a generated page, then run the script again. Those two Python files mark the service pages, privacy policy, and SMS terms as drafts until Cedric reviews them. Leave that status in place.

## How a change goes live

No config file in the repo names a host. GitHub's records show two, and both publish when a commit lands on `main`.

- **GitHub Pages** builds branch `main`, folder `/`, to `https://ecrof-media-company.github.io/client-cedric-collins/`. No custom domain is attached. The homepage is the root HTML. The newer site is the `/preview-colors/` path on that same URL.
- **Vercel** project `cedric-collins-law` (team `toure815s-projects`) deploys every pull request as a Preview. The Preview link is in the Vercel comment on the PR. Use that link. A merge to `main` also deploys Production on that same project. The stable production domain is not written down in this repo, so do not guess it.

The HTML uses `https://www.cedriccollinslaw.com/` as the canonical site. That domain is not the GitHub Pages domain. A merge does not prove the law firm's public domain changed.

GitHub Pages does not build a preview for a pull request. The Vercel Preview link is the preview you hand to Toure. Also say which folder you changed, so he knows whether he is looking at `/` or `/preview-colors/`.

## Working rules

1. Work on a branch. Do not commit on `main`.
2. Open a pull request into `main`.
3. Put the Vercel Preview link from the PR comment in the handoff, and name the folder you changed. Check the page locally first, at a wide width and at about 375px.
4. Stop there. Toure approves the preview, then someone merges. Nothing reaches `main` without his yes.
5. Never commit secrets, API keys, form IDs, or `.env` files. Leave `REPLACE_WITH_FORM_ID`, `REPLACE_WITH_NEWSLETTER_FORM_ID`, and `REPLACE_WITH_GHL_WEBHOOK_URL` as placeholders until Toure supplies the real value.
6. Never ask Cedric, or anyone at the firm, for a password, a hosting login, a form key, or an API key. Ask Toure.

## Do and don't

- Keep each page's title, description, canonical link (the official URL in the page head), and the data scripts already in the head.
- Keep the line that says the site is general information, not legal advice, and that a visit or a form does not create an attorney-client relationship.
- Keep `noindex` on `preview-colors` until Toure says that version is the public site.
- Leave the bottom-right corner empty. A GoHighLevel chat widget is planned there and is not installed yet.
- On the free consultation page, stage 2 can collect children's names and dates of birth. Send that form only to GoHighLevel or another secure handler. Do not add Social Security or finance fields. The page leaves those out on purpose.
- `intake-preview.html` is a sample for Cedric. It is `noindex`, it is not in the nav, and it sends no data. Leave it that way.
- Photo credits live in `preview-colors/img/CREDITS.md`. The headshot is `cedric-collins.jpg`. Do not swap it for a stock photo.
- When you add or rename a public page in `preview-colors`, update `sitemap.xml` and `llms.txt`. The builder rewrites the sitemap when you run it.
- Do not fill in a fake form id. Do not add a framework or a new host for a copy change. Do not commit new files under `scripts/__pycache__`.
- Pages point at `og-image.jpg`, and that file is not in the repo. Do not pretend it is there.
- Do not tell the client the public site is updated until Toure confirms the domain he cares about actually changed.

## How to hand off (staff)

1. Branch off `main` and edit only the folder the task names.
2. Serve the repo and click through the changed page on a wide screen and at about 375px wide.
3. Push the branch and open a pull request to `main`. Say what changed, which folder, and paste the Vercel Preview link from the PR comment.
4. Send the PR link to Toure and stop. He signs off on the preview before anyone merges.
5. After the merge, GitHub Pages and Vercel both update from `main`. Root files are the homepage. `preview-colors` stays at `/preview-colors/` unless Toure asks to swap them.

## Ask Toure before you guess

The files do not say which host the client should see, what the stable Vercel production domain is, whether `www.cedriccollinslaw.com` points at either host, which folder new work should use, or when the form placeholders and `noindex` tags should change. Pull request previews are settled: Vercel posts one on project `cedric-collins-law`.
