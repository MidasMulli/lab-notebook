# Notebook entry template

Copy `entries/<date>-<slug>/index.html` from the newest entry and keep this order:

1. **Head metadata:** `<title>`, `<meta name="description">`, `og:type="article"`, `og:url`, `og:title`, `og:description`, `og:image` (pointing to the entry's `card.jpg` or poster image under `assets/`), `twitter:card="summary_large_image"` (or `summary` if no image exists), `twitter:title`, `twitter:description`, `twitter:image`, and `<link rel="alternate" type="application/atom+xml" title="Lab notebook" href="../../feed.xml">`.
2. **Header:** title (plain words, no hype), date, two or three tags.
3. **Lead visual:** live video when one exists, otherwise the strongest figure. Caption says what the viewer is seeing and what the host versus the chip did.
4. **Claim:** one or two sentences, the result in plain words, bounded to what was tested.
5. **Numbers:** a small table, each value checked against its source, with exact counts preferred where rounded summaries obscure them, with its complement (n, the baseline, the control).
6. **The part worth knowing:** optional; the surprise or the trap a reader should take away.
7. **Limits box:** host versus chip roles, what was not tested, stronger and weaker controls and relevant failed checks, no speed or energy claim unless measured.
8. **Check it yourself:** available repository or release links (exact files), with missing or unrechecked artifact limits stated, the X post, data credits.

Rules: no em dashes; no "first" or novelty claims; AKD1500 reverse-engineering details (native rule, program/config formats, routing, selector state) never appear; wording checked by Astra before publishing; add the card with `data-arcs` to `index.html` (newest first), update `feed.xml`, and update the profile README's latest list.
