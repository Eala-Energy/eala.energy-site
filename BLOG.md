# Blog ("Insights") — instructions for agents

The site is plain static HTML served by GitHub Pages straight from `main`. Pages runs Jekyll only
to copy files: no page has front matter, and `_config.yml` lists what is kept out of the website.
Posts are Markdown files in `blog/posts/`. `tools/build_blog.py` (Python 3.9+, standard library only)
turns them into static HTML that is committed with the post.

## Add a post

```bash
git switch main && git pull && git switch -c post/<slug>
python3 tools/build_blog.py --new "Post title"   # creates blog/posts/<slug>.md with today's dates
# write the post (front matter + body), then:
python3 tools/build_blog.py                      # generates pages, feed, sitemap, llms.txt, nav links
python3 tools/build_blog.py --check              # must print "ok"
```

Copying `blog/posts/_template.md` to `blog/posts/<slug>.md` works too. The template lists every
field and every supported Markdown feature.

## Front matter

```yaml
---
title: "Title as it should appear in search results"
description: "One sentence, at most 155 characters."
date: 2026-11-02          # first publication, YYYY-MM-DD
updated: 2026-11-02       # last substantive edit, YYYY-MM-DD, never earlier than date
slug: title-in-latin-letters
tags: [curtailment, ai-compute]
linkedin_url: https://www.linkedin.com/posts/...   # optional
image: /blog/img/title-in-latin-letters.jpg        # optional, defaults to /preview.png
image_alt: "What the picture shows"                # required when image is set
image_caption: Illustration                        # optional, shown under the cover
image_on_page: no                                  # optional, use the image for link previews only
---
```

The build stops with an error (and writes nothing) if any rule below is broken.

| Field | Rule |
|---|---|
| `title` | required |
| `description` | required, at most 155 characters (meta description, /blog/ list, RSS) |
| `date`, `updated` | required, `YYYY-MM-DD`, `updated` ≥ `date` |
| `slug` | required, lowercase latin letters, digits and single hyphens; unique; becomes `/blog/<slug>/` |
| `tags` | required list, may be empty: `[]` |
| `linkedin_url` | optional, `https://www.linkedin.com/...`; adds "Discussion on LinkedIn" under the post |
| `image` | optional, a file in `blog/img/` (path starting with `/`) or an `https://` URL; the file must exist. Shown as the cover and used as the LinkedIn/search preview |
| `image_alt` | required when `image` is set: what the picture shows, for screen readers |
| `image_caption` | optional, needs `image`: a short line under the cover. Use `Illustration` for generated or drawn covers, so no one reads them as photos of eala sites |
| `image_on_page` | optional, `yes` (default) or `no`, needs `image`. `no` keeps the image as the LinkedIn/search preview but shows no cover: use it when the post opens with a video that looks the same |

**Cover images:** put them in `blog/img/` and name them after the slug: `blog/img/<slug>.jpg`.
Use JPEG or PNG, at least 1200 px wide, about 1.9:1 to 16:9 (LinkedIn crops to 1.91:1), and
ideally under 300 KB. The build reads the size from the file for `og:image:width/height`.

Unknown fields and the string `TODO` anywhere in a post are errors, so unfinished posts cannot ship.

## Writing rules

- **Sources:** cite every number and claim as a Markdown link to the source.
- **Updates:** when you change the substance of a published post, set `updated` to today and rebuild.
  Typo fixes do not need it. Never change `slug` after publication: the old URL would 404.
- **Headings:** the title is the page's only H1. Start sections with `##`; a `#` is turned into `##`.
- **Positioning:** lead with "distributed AI compute infrastructure". Do not lead with battery,
  BESS or storage; that part is the "energy-resilience layer". No financial jargon (IRR, arbitrage,
  LP, returns). Tone: neutral and institutional.
- **Figures:** use only numbers already on the site (3–10 MW, 6–8 hr) or numbers with a cited
  source. Do not invent company metrics.
- **Drafts:** a file whose name starts with `_` is never built. The Markdown sources, `tools/` and
  this file are not published on eala.energy (see `_config.yml`), but the GitHub repository is
  public, so never commit anything confidential, drafts included.

### Supported Markdown

Paragraphs, `##`–`######` headings, **bold**, *italic*, `code`, links `[text](url)`, autolinks
`<https://...>`, numbered source markers `[[1]](url)`, images `![alt](/path.png)`, videos (see below), one-level `-` and `1.` lists, `>` quotes, fenced code
blocks, `---` rules and simple pipe tables. Not supported: raw HTML (shown as text), nested lists,
footnotes, URLs that contain parentheses. Put images in `blog/img/` and always write alt text.

### Videos

Videos are MP4 files in the repository, embedded on a line of their own anywhere in the body:

```markdown
![Caption shown under the video and read by screen readers](/blog/video/<name>.mp4)
```

Each video is three files in `blog/video/` with the same lowercase latin name:

| File | |
|---|---|
| `<name>.mp4` | required: H.264 + AAC, "fast start", at most 30 MB |
| `<name>.jpg` | required: the poster shown before play; it also sets the player's size |
| `<name>.vtt` | optional: English captions (WebVTT); shown by default when present |

Prepare any source file (iPhone `.mov`, screen recording, export from an editor) with:

```bash
ffmpeg -i source.mov -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p \
  -vf "scale='min(1280,iw)':-2" -c:a aac -b:a 96k -movflags +faststart blog/video/<name>.mp4
ffmpeg -ss 1 -i blog/video/<name>.mp4 -frames:v 1 -q:v 3 blog/video/<name>.jpg   # poster: frame at 1 s
```

At these settings a minute of talking head or slides comes to roughly 5–15 MB. If a video is
over 30 MB, raise `-crf` (28–30) or shorten it. Keep videos short (a few minutes at most): every
file stays in the repository history for good, even after the post is deleted. The build checks
the codec, the fast-start layout, the size, the poster and the caption, and stops with an error
naming the problem. A video **without a sound track** plays like an animated picture:
muted, on a loop, starting when it scrolls into view (not for readers who ask their system for
reduced motion; they get the play button). Drop the audio with `-an` instead of `-c:a aac -b:a 96k`
when a clip is meant to be silent. A video **with sound** waits for the reader to press play. Neither loads
anything before it is needed (`preload="none"`), and
the post's structured data gets a `VideoObject` for search engines.

Do not add front matter (`---` at the top) or `{{ }}` / `{% %}` to any HTML file: Jekyll would
start processing it. The generated pages never contain them.

## Preview locally

```bash
python3 tools/build_blog.py && python3 -m http.server 8000
# open http://localhost:8000/blog/
```

## What the build changes

- `blog/index.html`, `blog/<slug>/index.html`, `blog/feed.xml`: generated, do not edit by hand.
  To change their layout, edit `tools/build_blog.py`.
- `index.html`: the "Insights" link in the menu and footer, between the `<!-- blog:nav -->` and
  `<!-- blog:footer -->` markers. Keep the markers.
- `sitemap.xml`: `/blog/` and every post, `lastmod` = `updated`.
- `llms.txt`: the `## Insights` section.

With no publishable posts, all of the above are removed, so an empty blog is never live.
Deleting a post's `.md` file and rebuilding removes its page.

## Publishing

Publishing happens **only through a pull request into `main`**. Merging the PR deploys the site
within a couple of minutes. Never push to `main` directly. Before opening the PR:

1. `python3 tools/build_blog.py --check` prints `ok`.
2. The post looks right at http://localhost:8000/blog/<slug>/, at desktop width and at 390px.
3. Commit the `.md` file, its image **and** all generated files together.

## After publishing

When a merge changes `sitemap.xml`, the `IndexNow` GitHub Action waits for the deploy and sends the
new and updated URLs to IndexNow (Bing, Yandex and others). Nothing to do by hand for those engines.
Google does not take part: request indexing for a new post in Search Console.

To resubmit every URL, run the `IndexNow` workflow from the Actions tab. To see what would be sent:
`python3 tools/indexnow.py --dry-run`. The `<key>.txt` file in the site root proves ownership. It is
public by design; do not delete it.
