---
title: 'Giving Boring Tranquility a 2026 Glow-Up (Without Adding a Framework)'
layout: post
---

This blog has always been intentionally minimal: plain Perl-generated static HTML (`bss`), Skeleton CSS, a handful of templates, and a desert-rubble masthead photo with *BORED* spray-painted across a slab of concrete.

Today I sat down with my local AI assistant to make the site feel a little more alive for the waning days of 2026—without turning a fast static blog into a bloated JavaScript app. What started as "the masthead font is boring" turned into a rapid-fire back-and-forth that touched almost every template on the site.

Here is what changed, why, and the little detours along the way.

## 1. A Masthead Font That Changes Every Visit (Even on Back)

The first itch was simple: the **Boring Tranquility** masthead title was too plain. We loaded 12 expressive display fonts (`Bungee Shade`, `Press Start 2P`, `Creepster`, `Rubik Glitch`, `Monoton`, `Permanent Marker`, `Pacifico`, `Lobster`, `Silkscreen`, `Bangers`, `UnifrakturMaguntia`, and `VT323`) and wired a tiny inline script to pick a fresh one on every page load, using `sessionStorage` so it never repeats the same font twice in a row.

Then I immediately caught a classic modern-browser gotcha: **clicking the Back button from a post didn't change the font.** Because browsers restore the index page from **bfcache** (Back/Forward Cache), inline scripts don't re-run. The fix was three lines:

<pre><code>window.addEventListener("pageshow", function(e) {
  if (e.persisted) pickFont();
});</code></pre>

Now every reload *and* every trip back from a post deals a new masthead font.

## 2. Post Dates on the Index: Iterating Toward Less

Next, I wanted readers to see when each post was originally written. Because every post filename in `bss` already starts with `YYYY-MM-DD`, we didn't need to touch the static site generator at all—just Template Toolkit in `index.tmpl`:

1. First pass: `11-12-2026` (`DD-MM-YYYY`).
2. Second pass: italicized with a month abbreviation (*`11-Dec-2026`*).
3. Final pass: just italicized **`Mon YYYY`** (*`Dec 2026`*, *`Nov 2026`*).

We briefly toyed with putting word counts on the left side too, but decided against it—`Mon YYYY` gives just enough context without turning a clean reading list into a spreadsheet.

## 3. Killing the Blinding White: Warm Light &amp; Cozy Dark Mode

The old `#ffffff` background was harsh at night (and honestly even during the day). Rather than pulling in a third-party theming library, we leaned on CSS custom properties already in `index.css` and built two softer palettes:

<table style="width: 100%; border-collapse: collapse; margin: 1.2em 0;">
  <thead>
    <tr style="border-bottom: 2px solid var(--border-color); text-align: left;">
      <th style="padding: 8px;">Token</th>
      <th style="padding: 8px;">Warm Light Mode</th>
      <th style="padding: 8px;">Cozy Dark Mode</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid var(--border-color);">
      <td style="padding: 8px;"><strong>Background</strong></td>
      <td style="padding: 8px;"><code>#f6f4ef</code> (warm paper)</td>
      <td style="padding: 8px;"><code>#181a1f</code> (warm slate)</td>
    </tr>
    <tr style="border-bottom: 1px solid var(--border-color);">
      <td style="padding: 8px;"><strong>Surfaces &amp; Code</strong></td>
      <td style="padding: 8px;"><code>#edeae2</code> / <code>#ebe7de</code></td>
      <td style="padding: 8px;"><code>#22252c</code></td>
    </tr>
    <tr style="border-bottom: 1px solid var(--border-color);">
      <td style="padding: 8px;"><strong>Body Text</strong></td>
      <td style="padding: 8px;"><code>#262626</code> (soft charcoal)</td>
      <td style="padding: 8px;"><code>#e4e2da</code> (soft cream)</td>
    </tr>
    <tr style="border-bottom: 1px solid var(--border-color);">
      <td style="padding: 8px;"><strong>Links / Accent</strong></td>
      <td style="padding: 8px;"><code>#255f7a</code></td>
      <td style="padding: 8px;"><code>#7cc4fa</code></td>
    </tr>
  </tbody>
</table>

It automatically respects your OS `prefers-color-scheme`, adds a small **&#9728;&#65039; / &#127769;** toggle in the top-right corner persisted in `localStorage`, and runs a 5-line pre-paint script in `&lt;head&gt;` so there is zero white flash on reload.

## 4. Retiring the 1990s W3C GIFs (and Hitting 0 W3C Errors)

Turning on dark mode immediately exposed a relic: the old W3C `.gif` navigation buttons (`back.gif`, the cryptic magnifying-glass-and-paper `index.gif`, and the footer's XHTML/CSS badges + CSS sheep) either vanished into the dark background or didn't make sense anymore.

We replaced them with clean, accessible, theme-aware HTML:
- Post navigation: **`&larr; All posts`** at the top, and **`&larr; All posts &middot; Top &uarr;`** at the bottom.
- Footer: a single bordered line with a `mailto:` link on my name, copyright years, an **RSS** link, and the last-modified date.

Along the way, we also ran the production HTML through the **W3C Nu HTML Validator**. The only real production error was unencoded `&lt;` / `&gt;` characters inside our inline SVG emoji favicon `data:` URI (plus four HTML5 info notices for XHTML trailing slashes on `&lt;meta /&gt;`). Percent-encoding the favicon URI and dropping the trailing slashes brought the validator down to **`0 errors, 0 warnings`**.

## 5. Framing the Masthead Photo

Finally, we looked at the *BORED* desert-rubble masthead photo itself. The photo stays—it's the soul of the site—but we swapped out the slanted CSS `clip-path` polygon for a clean `12px` rounded editorial frame that aligns with the column, adds a subtle film-grade contrast, dims slightly in dark mode so the bright concrete doesn't glare, and lifts gently on hover.

All told: ~30 minutes of back-and-forth, zero new dependencies, `0` W3C errors, and a blog that feels right at home in late 2026.
