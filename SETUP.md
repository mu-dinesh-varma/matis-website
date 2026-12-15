# MATIS website: setup and daily use

The website is plain, fast static pages. The dashboard (MATIS Studio) lives at `/admin/` on the same site and saves changes straight to GitHub. GitHub then republishes the site automatically, usually within a minute. Nobody signs in to the website; each editor connects the dashboard to GitHub once per computer.

Works in Chrome, Edge, Firefox, Safari or Brave on Windows, macOS and Linux.

## One-time setup (about 10 minutes, Dinesh)

1. **Create a free GitHub organization** (recommended), for example `matis-nitw`: github.com → your avatar → *Your organizations* → *New organization* → Free. Invite Vijay sir as an owner or member. (Organization repos let both of you create repo-only access keys.)
2. **Create the repository** in that organization: *New repository* → name `matis-website` → **Public** (needed for free GitHub Pages) → Create.
3. **Upload the site**: on the empty repo page click *uploading an existing file*, drag in **everything inside this folder** (`index.html`, `fonts/`, `admin/`, `content.json`, …) and click *Commit changes*.
4. **Turn on hosting**: repo → *Settings* → *Pages* → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save. After a minute the site is at `https://matis-nitw.github.io/matis-website/` and the dashboard at `…/matis-website/admin/`.
   - Own domain (e.g. `matis.nitw.ac.in`): add it under *Settings → Pages → Custom domain* and ask the NITW IT team for a CNAME record to `matis-nitw.github.io`.
   - Prefer a private repository? Connect it to Cloudflare Pages or Netlify (both free, "deploy from GitHub", no build command, output folder `/`). The dashboard works the same.

## Connect the dashboard (once per person, per computer)

1. Open https://github.com/settings/personal-access-tokens/new
2. Name: `MATIS dashboard`. Expiration: 1 year. **Resource owner: the organization** (e.g. `matis-nitw`).
3. Repository access: *Only select repositories* → `matis-website`.
4. Permissions → Repository permissions → **Contents: Read and write**. Generate and copy the token.
5. Open the dashboard (`…/admin/`), enter `matis-nitw/matis-website`, branch `main`, paste the token, keep *Remember on this computer* ticked, Connect.

The token is stored only in that browser. Use *Sign out of this computer* on shared machines. If a token leaks, delete it on the same GitHub page; nothing else changes.

## Everyday use

- **Publications**: add, edit, delete; star up to 3 to feature them on the home page; tick *Highlight* for the big card on the Publications page. Year groups, filters, search, paper counts and the metrics/area numbers update automatically. A live preview shows the exact card.
- **Presentations**: add talks/posters/seminars. The first one replaces the "records will be added soon" box with a searchable timeline; deleting them all brings the box back.
- **People**: three lists, *Current members* (name, role, topic, joined year, optional email/profile link and photo), *Interns* (institution, project, period) and *Alumni* (degree, thesis, years, where they are now). The graduation-cap button on a current member moves them to Alumni in one step. Photos are cropped square and compressed to ~15 KB WebP automatically. Every person can have a round photo (initials are shown when there is none) and profile links: email, website, Google Scholar, ORCID, LinkedIn, ResearchGate, GitHub. Icons appear only for links that are filled in. The *PI profile* tab holds Dr. Choyal's photo and links (used on the People and Contact pages). One clearly marked example member, intern and alumnus are included to show the layout: edit or delete them. Empty lists show a tidy "will be listed here" note on the site.
- **Software**: add the group's web apps and tools (name, status Live/Beta/Coming soon, description, app link, source code, related paper, tags, screenshot). Screenshots are cropped to 16:9 and compressed automatically. Until the first app is added the page shows a tidy "will be listed here" note.
- **Page editor**: pick a page, click any text to change it. Hover a card to *Duplicate*, move, *Hide* or delete it (positions, FAQ items, research points…). Click the PI photo on the People page to upload a photo. Click *Link* on a link or button to change where it goes. Preview at Desktop / Tablet / Phone width.
- **Publish**: one click commits all changes to GitHub with a short note; *Recent changes* on the Overview shows who changed what. *Discard changes* throws away unpublished edits. Unpublished edits survive closing the browser.
- If two people publish at the same moment, the second one is asked to reload first, so nobody overwrites the other.

## Notes
- `content.json` is the data behind publications, presentations, software (web apps) and people (current, interns, alumni); the dashboard keeps it in sync with the pages.
- The h-index on the Publications page is typed in by hand (Page editor), because it comes from Google Scholar.
