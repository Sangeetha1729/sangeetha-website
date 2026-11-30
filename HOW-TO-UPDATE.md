# How to update your website

Your site is plain HTML. There is no database, no build step and no yearly fee. Any change you make to a file goes live after you upload it to GitHub.

## Folder map

| File / folder | What it is |
|---|---|
| `index.html` | Home page: bio, buttons, highlight cards, **Latest news** |
| `research.html` | Research page with 6 project cards and their pop-ups |
| `publications.html` | MIIR publication, YAMC 2025, talk clips, ESGI 187 gallery |
| `imp/index.html` + `imp/imp.css` | Innovative Math Program mini-site (its own warm look) |
| `blog.html` | Blog card list |
| `blog/*.html` | One file per blog post |
| `about.html`, `contact.html` | About and Contact |
| `assets/img/` | Photos. Each photo has a large version (`name.jpg`) and a small version (`name-sm.jpg`) |
| `assets/video/` | Compressed videos (`name.mp4`) with cover images (`name.jpg`) |
| `assets/docs/` | Brochure PDF. Put your CV here as `cv.pdf` |
| `assets/css/site.css` | Colours and fonts. The variables at the top (`--teal`, `--accent`, …) restyle the whole site |

## Put the site live on GitHub Pages (free)

1. Open your repository `Sangeetha1729/sangeetha-website` on github.com.
2. Back up the old draft by making a branch called `old-draft` (Branch menu → type `old-draft` → Create).
3. On the `main` branch, delete the old files. Then use **Add file → Upload files** and drag in **everything inside** this folder, including the `assets`, `blog` and `imp` folders. Click **Commit**.
4. Go to **Settings → Pages**, choose *Deploy from a branch*, select `main` and `/ (root)`, then click Save. After 1–2 minutes the site is live at `https://sangeetha1729.github.io/sangeetha-website/`.

> **Tip:** If you rename the repository to `sangeetha1729.github.io`, the address becomes the shorter `https://sangeetha1729.github.io/`.

## Add a news item

In `index.html`, find `<!-- NEWS -->` and copy one line to the top of the list:

```html
<li><time>Dec 2026</time><p>Your news text here.</p></li>
```

## Add a blog post

1. Copy any file in `blog/`, for example `blog/graduation-day.html`, and rename the copy (e.g. `blog/my-new-post.html`).
2. In the copy, change the title in `<title>`, the date and `<h1>`, and replace the text between `</header>` and `<nav class="post-nav">`.
3. Update the "← Previous post / Next post →" links at the bottom of the new post. Also update the links in the post that comes before it.
4. In `blog.html`, copy one `<a class="card" …> … </a>` block to the top of the list and change its link, photo, date, title and preview.

## Add a photo

1. Resize the photo to about 1600 px wide. Free tools: squoosh.app or Windows Photos → Resize.
2. Save it twice: `assets/img/myphoto.jpg` (large) and `assets/img/myphoto-sm.jpg` (about 640 px wide).
3. To add it to a gallery, copy an existing `<figure>…</figure>` block inside that gallery and change the file names and caption.

## Add a video

Keep each video under about 10 MB (a free tool is handbrake.fr with the "Fast 720p30" preset). Upload it to `assets/video/` and copy an existing `<figure><video …></figure>` block.

You can also upload the video to YouTube as *Unlisted*. Then choose **Share → Embed**, copy the code and paste it into the page.

## Turn on the CV and Google Scholar buttons

In `index.html`, find the comments next to the LinkedIn button and remove the `<!--` and `-->` around each line.
- CV: put your file at `assets/docs/cv.pdf`.
- Google Scholar: replace `PASTE-GOOGLE-SCHOLAR-LINK` with your profile URL.

## Contact form

The form uses **FormSubmit** (free, no account needed). The first time anyone sends a message, FormSubmit emails `sangee.mat1729@gmail.com` an activation link. Click it once, and from then on all messages arrive in your inbox. Send yourself a test message after launch to do this.

## Custom domain (optional, about £10–15 a year)

1. Buy a domain such as `sangeethasampath.com` in your own name from Cloudflare Registrar, Porkbun or Namecheap.
2. On GitHub, go to **Settings → Pages → Custom domain**, type the domain and click Save. Then tick **Enforce HTTPS**.
3. At your domain company, add these DNS records:
   - four `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
   - a `CNAME` record for `www` pointing to `sangeetha1729.github.io`

## Google search (SEO)

Every page already has a title and a description. After launch:
1. Add the site at search.google.com/search-console.
2. Ask Google to index your home page.
3. Link to the site from your LinkedIn and GitHub profiles. This helps Google find it fastest.
