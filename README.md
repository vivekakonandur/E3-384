# E3 384 course page

This repository holds the course page for E3 384, Advanced Topics in Energy-Efficient Digital Systems. GitHub Pages turns these files into the website. This README is not shown on the website.

## What each file does

| File | What it holds | How often you edit it |
|------|---------------|-----------------------|
| `index.md` | All the text of the page: announcements, schedule, assignments, materials | Often |
| `_config.yml` | Course title, term, your name and email, and the page style | Rarely |
| `assets/style.css` | Colours, fonts and spacing | Almost never |
| `_layouts/default.html` | The frame around the page (title block and footer) | Almost never |
| `files/` | PDFs you upload for students (create it when you upload the first file) | When you post material |

## One-time setup

1. Sign in at github.com (create a free account if you do not have one).
2. Click **+** at the top right, then **New repository**. Give it a short name such as `E3-384`, set it to **Public**, and click **Create repository**. The name becomes part of the web address.
3. On the new repository page, click **uploading an existing file**. Drag in everything from the unzipped folder: `index.md`, `_config.yml`, `README.md`, and the folders `_layouts` and `assets`. Click **Commit changes**.
4. Go to **Settings**, then **Pages** in the left menu. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the branch **main** and the folder **/ (root)**, and click **Save**.
5. Wait one or two minutes and reload the Pages settings screen. It shows the address of the site, which has the form `https://YOUR-USERNAME.github.io/E3-384/`.

Check after step 3 that the repository shows `_layouts/default.html` and `assets/style.css` inside their folders. If a browser did not keep the folders, use **Add file**, **Create new file**, type `_layouts/default.html` as the name (typing the slash creates the folder) and paste the contents.

## Editing the page

1. Open `index.md` in the repository and click the pencil icon.
2. Change the text. The **Preview** tab shows roughly how it will look.
3. Click **Commit changes**. The website updates in about a minute.

You can also do this from the GitHub mobile app or a phone browser.

Keep the three lines at the very top of `index.md` (`---`, `layout: default`, `---`). The page breaks without them.

### Common edits

**Add an announcement.** Add a line at the top of the list under `## Announcements`:

```
- **12 January:** Assignment 1 is due on 20 January at 5 pm.
```

**Add a row to a table.** Copy an existing row and change the text. Each row is one line, and cells are separated by `|`. The columns do not need to line up.

**Post a file.** In the repository, click **Add file**, then **Upload files**, and upload the PDF into a folder named `files` (to create the folder the first time, drag in a folder named `files` from your computer that contains the PDF). Then link it in `index.md`:

```
| 1 | Memory overview and primer | [Slides](files/L01-slides.pdf) · [Notes](files/L01-notes.pdf) |
```

Use file names without spaces. A single file must be under 100 MB, and under 25 MB if you upload through the browser.

**Link to something elsewhere** (a form, a Teams folder, a paper):

```
[Submission form](https://example.com/form)
```

**Change the section links at the top.** The first line of `index.md` links to the sections. A link such as `(#schedule)` points to the heading `## Schedule`: the heading in lower case, with spaces replaced by hyphens. If you rename a heading, change its link to match.

## Changing the look

Open `_config.yml` and change the line `style: modern` to one of:

- `classic`: serif type and a centred title, like a printed syllabus
- `modern`: sans-serif type with a dark blue accent
- `technical`: monospace headings in black and grey

To change a colour, open `assets/style.css` and edit the `--accent` value in the block for your style.

## Things to keep in mind

- The site is public. Anyone with the link can read it and search engines can find it. Do not post marks, student lists, or copyrighted figures and papers.
- Deleting a file from the repository removes it from the site, but it stays in the repository history.
- If the page does not update, open the **Actions** tab. A red cross on the latest run means the build failed, usually because of a stray character in `_config.yml` or the top lines of `index.md`. Click the pencil on the file, undo the last change and commit again.
