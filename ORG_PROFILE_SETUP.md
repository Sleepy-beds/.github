# Sleepy-beds — Organization profile setup checklist

These items can only be set through the GitHub web UI (not the API/CLI). Work through
them once to make the org page look finished. The profile **README is already done**
(`profile/README.md` in this repo).

> Org settings live at: **https://github.com/organizations/Sleepy-beds/settings/profile**
> Public org page: **https://github.com/Sleepy-beds**

## Profile (Settings → Profile)

- [ ] **Profile picture / logo** — upload a square image, ≥ 500×500 px (PNG or SVG).
      The single most visible item. A simple 😴 + bed mark or wordmark works.
- [ ] **Display name** — e.g. `Sleepy-beds` (or `Sleepy Beds`).
- [ ] **Description** — short tagline, e.g.
      `Open-source SDKs & integrations for the Beds24 PMS.`
- [ ] **Email (public)** — a contact address, e.g. `okada@norasinc.jp`.
- [ ] **URL** — website/link. Use the monorepo for now:
      `https://github.com/Sleepy-beds/beds24-platform` (swap to a docs site later).
- [ ] **Location** — optional, e.g. `Japan`.
- [ ] **Social accounts** — add X/Twitter etc. if you want them on the profile.

## Public org page (https://github.com/Sleepy-beds)

- [ ] **Pin repositories** — click *Customize your pins* and pin
      **beds24-platform** (and future packages) so they show at the top.
- [ ] Confirm the **profile README renders** (it pulls from `profile/README.md` here).

## Repository polish (per repo → About ⚙️)

- [ ] **beds24-platform → About**: set the website link and confirm topics
      (`beds24`, `sdk`, `typescript`, `pms`, `line`, …) are present.
- [ ] Add a **social preview image** (repo → Settings → Social preview) for nicer
      link unfurls on X / Slack / etc.

## Optional governance (Settings)

- [ ] **Verified & approved domains** — verify a domain if you have one (adds a
      "verified" badge).
- [ ] **Member privileges / base permissions** — review default repo permissions and
      whether members can create public repos.
- [ ] **Default branch name** = `main` for new repos.

## Related: npm organization (for publishing)

Publishing the `@sleepy-beds/*` packages needs a **matching npm org**, which is separate
from GitHub. See [`beds24-platform/PUBLISHING.md`](https://github.com/Sleepy-beds/beds24-platform/blob/main/PUBLISHING.md).

- [ ] Create npm org `sleepy-beds`: https://www.npmjs.com/org/create
- [ ] Add an `NPM_TOKEN` automation token as a secret in **beds24-platform**
      (`Settings → Secrets and variables → Actions`) to enable the release workflow.
