# LavaMoon website

Static site for lavamoonai.com, served by GitHub Pages straight from the `main` branch root.

## Sections

The site has four sections, each with its own landing page and a card on the home page (`index.html`, under the `SECTIONS` comment):

- **AI systems** (`ai/index.html`): the newsletter archive, `tools/`, `guides/` and `issues/`. The issue list lives here now, not on the home page.
- **Games** (`games/index.html`): one card per game under the `GAMES` comment; also add the game to the home card under `HOME GAMES` (three newest at most).
- **Career** (`career/`): the free offer comparison calculator, which points to the interview playbook.
- **Templates** (`templates/`): free engineering document templates with a Copy as Markdown button; add each to the home card under `HOME TEMPLATES`.

Each section is an experiment in what earns money: AI systems sells the Gumroad products, Games and Templates send readers to the free calculator and the paid tools, and Career sends them to the playbook.

Pages are signed LavaMoon and carry no personal details.

Every page shares one header: the wordmark, the four section links (the current one marked `aria-current="page"`) and a Subscribe button. Copy it from any page when you add a new one. No build step: plain HTML, one stylesheet (`assets/site.css`), and an RSS feed. Pages link the stylesheets as `site.css?v=N`; raise N on every page when you change a stylesheet, so returning visitors get the new styles. `.nojekyll` turns off Jekyll.

## Adding a new issue

Copy the newest file in `issues/` to `issues/NN-short-slug.html` (two-digit issue number, lowercase words joined by hyphens), then replace its title, `<meta>` description, Open Graph tags, canonical URL, issue number, date and body; tables are real HTML tables and formulas are MathML, never images. Put a 1200×630 cover image at `assets/issues/NN-cover.png` and point `og:image` at it. In `ai/index.html`, add a new `<li>` at the top of the list under the `ISSUES` comment, and update the AI card on the home page. In `feed.xml`, add a new `<item>` at the top under the `ITEMS` comment, with an absolute `https://lavamoonai.com/...` link and an RFC 822 `pubDate` in UTC (`+0000`), and update `lastBuildDate`. Set the previous issue's "Next issue" teaser only if it is still true. Commit with the author `LavaMoon`, push to `main`, and Pages republishes within a minute or two. The site is light by default and switches to dark with the reader's system setting; each logo has a white version for dark mode and an `-ink` version for light mode.

## Tools and guides

`tools/` holds the product pages (inference calculator, training planner), and the free in-browser calculator (`cost-per-token-calculator.html`, plain JS: cost per token plus weekly utilization, same formulas and default GPU prices as the paid workbook). The free offer is the web try-out, not a download: `free-utilization-sheet.html` only redirects to it. Each Buy button has `href="#buy-..."` and a `<!-- GUMROAD -->` comment: replace the href with the Gumroad product link before the page goes live. `guides/` holds evergreen pages (GPU prices, self-host vs API); update their "Last checked" date and numbers when prices move. Add any new page to `sitemap.xml`.

## Games

`games/peak-hour.html` is Peak Hour, a single-file canvas game (plain JS, no libraries, English and Chinese) that sends players to the free calculator. Game rules sit between the `LOGIC START` and `LOGIC END` comments so a Node script can replay them to check difficulty. Its share preview is `assets/games/peak-hour-cover.png`.

`games/survive-the-week.html` is Survive the Week (打工人生存周), a single-file DOM game (plain JS, no libraries, English and Chinese): ten workplace messages with a 10-second timer, four meters and eleven endings, with a result card made for screenshots. Rules sit between `LOGIC START` and `LOGIC END` for balance checks in Node. Its share preview is `assets/games/survive-the-week-cover.png`.
