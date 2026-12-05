# Meet a Leaf

The website for **Meet a Leaf**, a blog where ecohydrologists answer questions. Built with [Quarto](https://quarto.org) and hosted free on GitHub Pages.

- **Posting a new interview?** Read [HOW-TO-POST.md](HOW-TO-POST.md). No coding needed.
- **Setting this up for the first time, or handing it off?** Read on.

## What's in here

| File or folder | What it is | Do you edit it? |
|---|---|---|
| `posts/` | One folder per post, each with an `index.qmd` and a photo | Yes, to add posts |
| `posts/_template/` | The fill-in-the-blanks post. Folders starting with `_` never appear on the site | Only to improve the template |
| `about.qmd`, `ask.qmd` | The About and "Ask a question" pages | Occasionally |
| `_quarto.yml` | Site title, menu, theme | Rarely |
| `styles.scss`, `styles.css` | Colors and look | Rarely |
| `.github/workflows/publish.yml` | Rebuilds and publishes the site after every commit | No |
| `tools/form-to-post.gs` | Optional Google Apps Script that turns form responses into draft posts | Set up once |

---

## One-time setup (first admin, ~30 minutes)

### 1. Create the committee's GitHub Organization
1. Sign in to GitHub with the **committee's shared account**, not a personal one. (Make one at github.com using the committee's shared email.)
2. Go to github.com/organizations/plan → choose **Free** → name it `meet-a-leaf` (or another available name).
3. Under **People**, invite at least two committee members and make them **Owners**.

### 2. Create the repository
1. In the organization, click **New repository**.
2. Name it exactly **`meet-a-leaf.github.io`** (replace `meet-a-leaf` with your organization name). This gives the site the address `https://meet-a-leaf.github.io`.
3. Make it **Public** (required for free GitHub Pages) and create it.
4. Click **uploading an existing file**, drag in **all files and folders** from this starter kit, and commit.
   - Hidden folders like `.github` may not show in your file browser. On a Mac, press **Cmd + Shift + .** in Finder to show them. If dragging doesn't pick it up, create the file on GitHub instead: **Add file → Create new file**, name it `.github/workflows/publish.yml`, and paste in the contents.

### 3. Turn on GitHub Pages
1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Go to the **Actions** tab, click **Publish site**, then **Run workflow**. After about 2 minutes the site is live.

### 4. Personalize
- If your organization isn't named `meet-a-leaf`, update `site-url` in `_quarto.yml`.
- Fill in the `EDIT ME` notes in `about.qmd`, `ask.qmd`, and the welcome post.
- Put your Google Form link in `ask.qmd`.

### 5. (Recommended) Require a second reviewer
**Settings → Branches → Add branch ruleset** (or "branch protection rule") for `main` → require a pull request with 1 approval. This means changes need a second committee member's OK before going live. Skip this until the committee is comfortable with the basic workflow.

---

## Handing off to a new chair

Do this every time leadership changes:

- [ ] Add the incoming chair as an **Owner** of the GitHub organization.
- [ ] Hand off the committee's shared GitHub and Google account credentials. Update the 2-factor phone or recovery email to the incoming chair.
- [ ] Transfer or share the Google Form, response Sheet, and drafts folder (they should already be owned by the shared Google account).
- [ ] Add new committee members to the organization; remove members who have left.
- [ ] Confirm there are always **at least two Owners**.
- [ ] Update the rotation schedule.
