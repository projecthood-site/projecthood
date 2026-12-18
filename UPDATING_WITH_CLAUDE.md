# Updating the Project H.O.O.D. website with Claude

This guide is for staff who keep projecthood.org up to date. Everything runs
in the cloud: nothing needs a particular computer. There are two ways to make a
change, and you pick by the kind of change.

| Kind of change | Use | Where |
|---|---|---|
| Wording, photos, events, careers, small page edits | The **website admin panel** | projecthood-admin.vercel.app (sign in with your staff email) |
| Anything bigger: new sections, layout, nav or footer, scripts, build changes | **Claude in the Project H.O.O.D. Website project** | claude.ai (any browser or phone) |

> You do **not** need to know HTML, and you do **not** need to install anything.

---

## How the collaboration model works (read this first)

- The **GitHub repo `projecthood-site/projecthood` is the shared source of truth.**
  Nobody keeps their own copy of the site. Claude works on the repo directly in
  the cloud, and the admin panel reads and writes the same repo.
- Edits are saved to the **`staging`** branch first. Nothing goes live until
  `staging` is merged into **`main`** (see "Review, then publish" below).
- To add a person, add them as a collaborator on the repo:
  GitHub, `projecthood-site/projecthood`, **Settings, Collaborators, Add people**.
  To give them admin panel access, add them on the admin panel's **Team** screen.

---

## Option A: the admin panel (content edits)

1. Open projecthood-admin.vercel.app and sign in. A sign-in link is emailed to you.
2. Open the page you want in the editor. Describe the change to Claude in the
   editor, or edit the text directly.
3. Use **Preview** to check it, then **Publish** when it looks right. Publish
   runs its pre-publish checks and merges `staging` into `main`.

## Option B: Claude in the project (bigger changes)

Open the Project H.O.O.D. Website project on claude.ai and describe the change in
plain English. Claude edits a copy in the cloud, shows you what changed, and opens a
**pull request** on GitHub. Nothing is published until you approve the merge.

Helpful prompts:

- *"On the Health & Wellness page, change the clinic hours to Tuesdays 9-1."*
- *"Add this YouTube video to the Youth Programming page: <paste the embed code>."*
- *"Update the 2025 impact numbers on the Workforce page: 1,200 placements, $21/hr average."*
- *"Swap the donate button link to this new NetworkForGood URL: <paste>."*

Claude follows the rules in **CLAUDE.md**: brand colors and fonts come from the
design tokens, nav and footer changes go through `_build.py`, and it asks before
publishing, merging, deploying or deleting anything.

---

## Review, then publish

There are two gates on purpose, so nothing ships by accident:

1. **Save to `staging`.** A change is committed to GitHub's `staging` branch (or
   a pull request branch). This does **not** make it live.
2. **Publish.** To update the live site, `staging` is merged into **`main`**,
   either with the admin panel's **Publish** button or by approving a pull
   request on GitHub. GitHub Pages then rebuilds from `main`, usually within a
   few minutes.

The site is rebuilt automatically after every change and once a day (5 AM
Central in winter, 6 AM in summer), which refreshes the Events page from
Eventbrite, the public Google Calendar and the admin panel, and removes
time-boxed banners such as the year-end video after their last day.

---

## Related systems

- **Event pages** (events.projecthood.org, the STAT staff app) are a separate
  project with their own release rules. Their code is in the private repo
  `projecthood-site/stat-app`.
- **Website admin panel** code is in `projecthood-site/projecthood-admin`. It
  keeps a GitHub token in its Vercel settings; a weekly check on this repo warns
  when that token is close to expiring (see `.github/workflows/token-check.yml`).

## Where to find more

- **CLAUDE.md** is the rules Claude follows (branch model, brand tokens, build).
- **SITEMAP.md** says what each page is for and who owns its content.
- **CONTENT_UPDATES.md** is plain-English notes on updating content.
- **LAUNCH_RUNBOOK.md** is the original go-live and DNS cutover procedure, kept
  for reference. The site has been live on projecthood.org since the cutover.
