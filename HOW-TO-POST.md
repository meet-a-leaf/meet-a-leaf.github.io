# How to publish a Meet a Leaf post

No coding or software installs needed. Everything happens on github.com in your web browser. Plan on 20–30 minutes for your first post and about 10 after that.

**Before you start, you need:**
- A free GitHub account (github.com → Sign up), added to the `meet-a-leaf` organization by a committee admin.
- The respondent's answers (from the Google Sheet or the auto-generated draft Doc).
- Their headshot photo, saved on your computer.

---

## Step 1. Rename the photo

On your computer, rename the photo file to `photo.jpg`, all lowercase. (If it's a `.png`, name it `photo.png` and change `photo.jpg` to `photo.png` in the post in Step 4.)

## Step 2. Copy the template

1. Go to the repository: **github.com/meet-a-leaf/meet-a-leaf.github.io**
2. Click the `posts` folder, then `_template`, then `index.qmd`.
3. Click the **copy icon** (two overlapping squares, top right of the file) to copy the whole file.

## Step 3. Create the new post file

1. Go back to the `posts` folder.
2. Click **Add file → Create new file** (top right).
3. In the name box, type the folder and file name together, with slashes:
   `2026-12-01-smith/index.qmd`
   Use the publish date and the person's last name, lowercase, no spaces. Typing the `/` creates the folder.
4. Paste the template into the big text box.

## Step 4. Fill in the post

**The top section (between the two `---` lines) is picky.** Replace each ALL-CAPS placeholder but:
- Keep the quotation marks.
- Keep the date as `YYYY-MM-DD` (e.g., `2026-12-01`).
- Topics go inside the square brackets, separated by commas: `[groundwater, forests]`.
- Leave `draft: true` in for now.

**Below the second `---`**, paste the bio, then each question and answer:
- Each question starts with `## ` (two pound signs and a space).
- Leave a blank line between paragraphs.
- `*italics*` and `**bold**` work as you'd expect. Links: `[link text](https://example.com)`.

## Step 5. Save (commit)

1. Click the green **Commit changes…** button.
2. In the box, write a short note like `Add Smith post (draft)`.
3. Click **Commit changes**.

## Step 6. Upload the photo

1. Open the new folder you created (e.g., `posts/2026-12-01-smith`).
2. Click **Add file → Upload files**, drag in `photo.jpg`, and click **Commit changes**.

## Step 7. Check it, then publish

Because of `draft: true`, the post is saved but hidden from the site.

1. Ask the respondent or a fellow committee member to read the file on GitHub (send them the link to it).
2. When it's approved, open `index.qmd`, click the **pencil icon** (Edit), delete the whole `draft: true` line, and commit.
3. Wait about 2 minutes, then refresh the website. Your post is live.

Finally, mark the response as **Posted** in the Google Sheet.

---

## Something went wrong?

**A red x appeared next to my commit.** The site didn't rebuild, but the live site is unchanged, so nothing is broken for readers. The cause is almost always the top section of your post:
- a missing or extra quotation mark,
- a date not in `YYYY-MM-DD` form,
- a missing `]` around categories,
- a line indented with spaces.
Fix it, commit again, and the X should turn into a green checkmark.

**The photo doesn't show up.** Check that the file name in the folder exactly matches the `image:` line and the `![](photo.jpg)` line, including lowercase and `.jpg` vs `.png`.

**I changed my mind or made a mess.** Every save is kept. Click **History** on any file to see and restore earlier versions, or ask an admin for help.

**Fixing a typo in an old post.** Open its `index.qmd`, click the pencil, edit, commit. That's it.
