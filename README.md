# Personal website

A small, fast static site built with [Astro](https://astro.build). Posts are Markdown files. Every push to `main` deploys to GitHub Pages.

- **Home** – one-line positioning statement and the latest posts
- **Writing** – every post, newest first
- **About** – short bio and links
- **Contact** – email link

Light and dark mode follow the visitor's system setting. The toggle in the header overrides it and remembers the choice. An RSS feed (`/rss.xml`) and a sitemap are generated automatically.

## Editing from your browser (no tools needed)

Every change below can be made on github.com. When you commit, the site rebuilds and is live in about a minute.

1. Open the file on github.com, e.g. `github.com/ajreling/website/blob/main/src/text/about.md`.
2. Click the **pencil icon** (Edit this file).
3. Make your changes, then click **Commit changes…**. Leave "Commit directly to the main branch" selected and click **Commit changes**.
4. Check progress in the **Actions** tab. A green check means it's live.

| What | File |
| --- | --- |
| Home page (everything on it except the post list) | `src/text/home.md` |
| Site-wide description, name, profile links | `src/site.config.ts` |
| About page text | `src/text/about.md` |
| Posts | `src/content/posts/*.md` |

**Writing a post:** open `src/content/posts/my-first-post.md`. It is a draft, so it isn't on the site. Replace the text, update `title`, `description` and `date`, change `draft: true` to `draft: false`, and commit. For more posts, open the `src/content/posts` folder, click **Add file → Create new file**, name it something like `my-next-idea.md` (the name becomes the web address), and paste in the top section from an existing post.

## Adding a new post

1. Create a Markdown file in `src/content/posts/`. The file name becomes the URL, so `src/content/posts/my-first-idea.md` is published at `/writing/my-first-idea/`.
2. Start it with frontmatter, then write the post in Markdown:

   ```markdown
   ---
   title: My first idea
   description: A one-sentence summary, used in search results and RSS.
   date: 2026-12-06
   ---

   The post body goes here. Use **Markdown** as usual.
   ```

   | Field         | Required | Notes                                                       |
   | ------------- | -------- | ----------------------------------------------------------- |
   | `title`       | yes      | The post title.                                             |
   | `date`        | yes      | `YYYY-MM-DD`. Posts are sorted by this date.                |
   | `description` | no       | Summary for meta tags and the RSS feed.                     |
   | `draft`       | no       | `true` hides the post in the live site but shows it in `npm run dev`. |

3. Preview it locally with `npm run dev` (see below).
4. Commit and push to `main`. The site rebuilds and deploys in about a minute.

Images: put them in `public/images/` and reference them as `![Alt text](/images/photo.jpg)`.

The build checks frontmatter. A missing `title` or a bad `date` fails the build with a clear error, and the broken version never goes live.

## Running locally

Requires Node.js 22.23.4 or newer.

```bash
npm install
npm run dev        # http://localhost:4321, live reload
npm run build      # production build into dist/
npm run preview    # serve the production build
```

## Personalizing

- **Home page text:** `src/text/home.md` (the post list appears where it says `<!-- post list renders here -->`)
- **Name, default description, email and links:** `src/site.config.ts`
- **About page text:** `src/text/about.md`
- **Colors and fonts:** CSS variables at the top of `src/styles/global.css`

## Deployment (GitHub Pages and a custom domain)

The workflow in `.github/workflows/deploy.yml` builds the site and publishes it on every push to `main`. You can also start it by hand from the Actions tab.

One-time setup:

1. **Set your domain** in two places:
   - `public/CNAME`: one line containing your domain, e.g. `www.yourdomain.com`
   - `astro.config.mjs`: `site: 'https://www.yourdomain.com'`
2. **Turn on Pages:** in the repo, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. **Point DNS at GitHub** at your domain registrar:
   - For `www.yourdomain.com`, add a `CNAME` record pointing to `<your-github-username>.github.io`.
   - For the bare `yourdomain.com`, add `A` records for `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153` (and optionally `AAAA` records for `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`).
4. **Set the custom domain:** in **Settings → Pages → Custom domain**, enter your domain. Once the certificate has been issued, check **Enforce HTTPS**.
5. (Recommended) **Verify the domain** for your account under GitHub **Settings → Pages**, so no one else can take it over.

DNS changes can take up to a day to take effect.

