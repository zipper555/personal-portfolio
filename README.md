# My personal website

A simple personal website made of plain HTML, CSS and JavaScript.
There's nothing to install and no build step. It works offline, and it
works on Netlify as it is.

```
personal-website/
├── index.html     ← all your text lives here
├── styles.css     ← colours, fonts, layout
├── script.js      ← small extras (mobile menu, animations, copy-email button)
├── README.md      ← this guide
└── images/        ← your photos, project screenshots, favicon, share image
```

---

## 1. Open the site on your computer

1. Find the `personal-website` folder (unzip it first if you downloaded a `.zip`).
2. **Double-click `index.html`.** It opens in your web browser.
3. After you edit a file and save it, go back to the browser and **refresh**
   (`Ctrl + R` on Windows, `Cmd + R` on Mac) to see the change.

> Tip: to edit the files, use a free code editor such as
> [Visual Studio Code](https://code.visualstudio.com/). Notepad or TextEdit
> also work, but in TextEdit choose **Format → Make Plain Text** first.

---

## 2. Put the project on GitHub

You only need to do this once. Pick **one** of the two options below.

### Option A: in the browser, no command line

1. Sign in at [github.com](https://github.com).
2. Click the **+** in the top-right corner, then **New repository**.
3. Name it, for example `personal-website`. Leave "Add a README" **unticked**,
   because you already have one. Click **Create repository**.
4. On the next page, click the **uploading an existing file** link.
5. Open your `personal-website` folder, select **everything inside it**
   (`index.html`, `styles.css`, `script.js`, `README.md` and the `images` folder),
   and drag it into the browser window.
6. Scroll down and click **Commit changes**.

Later, to update the site, open the file on GitHub, click the ✏️ pencil icon,
edit, and click **Commit changes**. Or drag in the new versions with
**Add file → Upload files**.

### Option B: with Git on the command line

1. Install Git from [git-scm.com](https://git-scm.com/downloads) if you don't have it.
2. On GitHub, create an **empty** repository called `personal-website`,
   following steps 1–3 of Option A.
3. Open a terminal (Mac: **Terminal**; Windows: **Git Bash**) and run these commands
   one at a time. Replace `YOUR-USERNAME` with your GitHub username:

   ```bash
   cd path/to/personal-website
   git init
   git add .
   git commit -m "First version of my website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/personal-website.git
   git push -u origin main
   ```

   If Git asks you to sign in, follow the prompt. Recent versions open a
   browser window for this.

4. From then on, every time you change something:

   ```bash
   git add .
   git commit -m "Describe what you changed"
   git push
   ```

---

## 3. Put it online with Netlify (it updates automatically)

1. Go to [app.netlify.com](https://app.netlify.com) and sign up with your
   **GitHub account**. That's the easiest way.
2. Click **Add new project**, then **Import an existing project**.
3. Choose **GitHub** and allow Netlify to access your repositories when asked.
   You can limit it to just `personal-website`.
4. Pick your `personal-website` repository.
5. On the settings screen:
   - **Branch to deploy:** `main`
   - **Build command:** leave it **empty**
   - **Publish directory:** leave it **empty**, or type `.`. Either one means
     "the project root".
6. Click **Deploy**. After a minute you'll get an address like
   `https://random-name-123.netlify.app`.
7. Optional: under **Project configuration → Change project name**, pick
   a nicer name, such as `yourname.netlify.app`. You can also add your own
   domain under **Domain management**.

**From now on, every push to GitHub redeploys the site automatically.**
Push a change, wait about 30 seconds, and refresh your site.

### After your first deploy: fix the share links

Social sites (LinkedIn, Slack, WhatsApp and so on) need the **full web
address** of your share image. Open `index.html`, find
`https://your-site.netlify.app` near the top (it appears 4 times), and
replace each one with your real Netlify address. Then push again.

---

## 4. Where to edit your text and images

### Text

Everything you'll want to change is in **`index.html`**. Search the file
for **`EDIT`** to jump to each spot.

| What | Where in `index.html` |
|---|---|
| Browser tab title, Google description, share text | The top of the file, inside `<head>` (search for `Your Name`) |
| Initials in the top-left | `nav__logo` |
| Location line and tagline | The **HERO** section |
| Bio and skills | The **ABOUT** section. Add or remove `<li>` lines for skills |
| Projects | The **PROJECTS** section. Each `<li class="card">…</li>` block is one project. Copy a whole block to add another, or delete one to remove it. Change `https://example.com` to the project link |
| Jobs and education | The **EXPERIENCE** section. Each `<li class="timeline__item">` is one entry |
| Email | The **CONTACT** section. Change it in **3 places**: `mailto:`, the visible text, and `data-email="…"` |
| LinkedIn / GitHub / CV | The **CONTACT** section. Delete any line you don't need |
| Footer name | The bottom of the file |

Tip: to use `<` or `&` in your text, write `&lt;` or `&amp;`.

### Images

The placeholder images have a dashed orange border, so they're easy to
spot. To replace one:

1. Put your image into the `images/` folder.
2. In `index.html`, change the `src="…"` to your file name.
3. Update the `alt="…"` text to describe the picture for screen-reader users.

| Placeholder | Replace with | Ideal size |
|---|---|---|
| `images/profile-placeholder.svg` | `images/profile.jpg` | 960 × 1120 px (portrait) |
| `images/project-placeholder-1.svg` (and 2, 3) | `images/project-1.jpg` (and 2, 3) | 1200 × 750 px |
| `images/og-image.png` | Overwrite it with your own (keep the same name) | 1200 × 630 px. This is the preview shown when your link is shared |
| `images/favicon.svg` | Edit the letters `SPS` inside it, or swap in your own icon | Square |
| `images/cv.pdf` (optional) | Add your CV with this exact name, or delete the "Download CV" line | — |

File names are **case-sensitive** online: `Profile.JPG` and `profile.jpg`
are different files on Netlify, even though they're the same file on your
computer. Using all lowercase avoids problems.

Keep photos under about 300 KB each so the page loads fast. A free tool
like [Squoosh](https://squoosh.app) can shrink them.

### Colours and fonts

Open **`styles.css`**. The colours are at the top, in `:root` (light mode)
and in the `@media (prefers-color-scheme: dark)` block (dark mode). Change
`--accent` to restyle the whole site in one go.

The site uses fonts that are already on every computer, so it works
offline. To use a different font, download it as a `.woff2` file, put it
in a `fonts/` folder, and add this at the top of `styles.css`:

```css
@font-face {
  font-family: "MyFont";
  src: url("fonts/MyFont.woff2") format("woff2");
  font-display: swap;
}
```

Then change `--font-sans` or `--font-serif` to start with `"MyFont",`.

---

## What's built in

- Works by double-clicking `index.html`, and works offline
- Layout that adapts from phone to desktop
- Light and dark mode that follow your device setting
- Keyboard friendly: a "Skip to content" link, visible focus outlines, and a
  menu you can close with Escape
- Smooth scrolling and gentle fade-in animations, switched off automatically
  for people who turn off motion in their device settings
- Meta tags for Google and for link previews on social sites
