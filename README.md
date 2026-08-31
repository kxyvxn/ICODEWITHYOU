# icodewithyou

Marketing site for icodewithyou — coding and robotics classes for kids in
Bishan, Singapore.

The live site is now **two plain HTML files**, no build step:

- `index.html` — the homepage (everything on one scrolling page)
- `dsa-robotics-coding-singapore.html` — a long-form guide article about DSA and robotics/coding

Each file contains its own CSS (in a `<style>` tag) and JavaScript (in a
`<script>` tag). Open either file by double-clicking it, or edit it in any
plain text editor (VS Code, Notepad, whatever you're comfortable with).

> **Note:** this project also still contains an older Next.js build of the
> same site (`app/`, `components/`, `content/`, `lib/`, `package.json`, and
> friends). It's not deleted, just no longer the active site — the two files
> above are what you should edit and deploy going forward. See
> `CONTENT-TODO.md` if you'd like that old version removed.

## Previewing changes

No server needed. Just double-click `index.html` (or
`dsa-robotics-coding-singapore.html`) to open it in your browser. Every time
you save the file and refresh the browser tab, you'll see your change.

## Changing text

Open `index.html` in a text editor and find the words you want to change —
it's plain HTML, so the visible text is right there between tags like
`<h1>...</h1>` or `<p>...</p>`. Anything wrapped in `[square brackets]` is a
placeholder that still needs real content — see `CONTENT-TODO.md` for the
full list of what's missing.

## Changing colours

Near the top of the `<style>` block in each file there's a `:root { ... }`
section with comments, e.g.:

```css
:root{
  --navy:#1E3A5F;   /* main dark colour — headings, header, footer */
  --gold:#F2B441;   /* warm accent — buttons, highlights */
  ...
}
```

Change a value once here and it updates everywhere that colour is used on
the page. Both files use the same colours — if you change one, update the
other to match.

## Changing the WhatsApp number

Every "book a class" / "ask about this class" button links to
`https://wa.me/6588633005?text=...`. That's +65 8863 3005 written without
spaces or the `+`. To change it, find-and-replace `6588633005` with your
number, same format (country code first, digits only), in both HTML files.

## Adding or replacing images

Real photos go in the `images/` folder. See `images/README.md` for the exact
filenames the site expects and recommended sizes. Until a file exists, the
site shows a plain coloured box with the image's alt text instead of a
broken-image icon — nothing looks broken, it just looks unfinished until you
add the real photo.

## Going live

**Fastest — Netlify Drop (free, ~30 seconds, no account needed to try it):**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag this whole project folder onto the page
3. You'll get a live URL immediately. Create a free account to keep it and add a custom domain later.

**GitHub Pages (free, needs a GitHub account):**
1. Push this folder to a GitHub repository
2. In the repo, go to **Settings → Pages**
3. Under "Build and deployment", set Source to **Deploy from a branch**, pick your main branch and the root folder
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

Either way, `index.html` is automatically served as the homepage.

## Writing a second guide article

`dsa-robotics-coding-singapore.html` is a template for long-form SEO guide
pages. To write another one:

1. Copy the file and rename it (e.g. `when-should-my-child-start-coding.html`)
2. Keep the `<style>` block, header nav, and footer as-is so it matches the rest of the site
3. Replace the `<title>`, meta description, JSON-LD, breadcrumb, table of contents, and article body with the new topic
4. Add a link to the new page in both files' nav bar and footer

Five topics worth writing next for a Singapore robotics/coding enrichment business:

1. **What age should my child start coding? A Singapore parent's guide**
2. **Scratch vs. real robotics kits: what actually teaches coding**
3. **How to prepare for SumoBot / robotics competitions in Singapore**
4. **CCA vs. enrichment class: what's the difference for a coding-minded kid**
5. **Is competitive math or competitive robotics better for my child?**

## After it's live

SEO takes months, not days. Once the site is live: submit it to
[Google Search Console](https://search.google.com/search-console), check
which queries it starts appearing for, and revisit
`dsa-robotics-coding-singapore.html` every May when MOE publishes new DSA
dates — a visibly current DSA page beats one that's merely first.
