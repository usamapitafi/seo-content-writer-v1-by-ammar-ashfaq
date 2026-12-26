---
name: seo-content-writer-v1-by-ammar-ashfaq
description: Researches, writes and verifies SEO articles with a strict ruleset (search intent, Google top 10 competitor coverage, keyword density, related-keyword coverage, internal links from the sitemap, meta title and description pixel limits, no filler, no em dashes) and a zero-dependency Python checker that reports every failure with its line and quote. Use when the user asks for an SEO article or blog post for a keyword, gives a main keyword plus related keywords, or wants an existing article checked against SEO rules.
---

# SEO Content Writer v1 by Ammar Ashfaq

The rules live in `agents.md`. The tool `tool/seo.py` measures, fetches and packages. It needs **Python 3.9+** and nothing else (standard library only, no `pip install`).

Set `SKILL=<this skill's folder>` and run `python3 "$SKILL/tool/seo.py" <command>` from the working directory, so `work/` and `out/` are created there and never inside the skill folder. Run `mkdir -p work` first.

You do the research and writing with your own web search and page fetching. The tool supplies exact data (related-keyword parts, density targets, sitemap link candidates, competitor structure) and runs every check. No AI API key is needed.

## Workflow

Copy this checklist and work through it:

```
- [ ] 1. Read agents.md completely
- [ ] 2. Intake message sent and answered (main KW, related KWs in order, site, optional details)
- [ ] 3. Brief: related parts, density targets, internal link candidates
- [ ] 4. Intent + SERP country decided, top 10 saved to work/serp.json
- [ ] 5. Competitor structure saved to work/competitors.json
- [ ] 6. Deep research done, work/research.json written
- [ ] 7. Article written to work/<slug>.md
- [ ] 8. finalize run; failures fixed in place (max 2 rounds)
- [ ] 9. Results reported to the user
```

**1. Rules.** Read `agents.md` from start to end before anything else. Follow its phases and rules exactly. User notes are absolute truth: when a note conflicts with a rule, the note wins.

**2. Intake (Phase 0): ask first.** Before running any command or search, send the user one intake message and wait for the reply. Fill in anything they already gave and ask them to confirm it or complete the rest. Send it as a plain message, because a multiple-choice form can't collect keyword lists:

```
Before I start, please send:
1. Main keyword (exactly as you want it targeted):
2. Related keywords, most important first (one per line, or "none"):
3. Your site (domain):
4. Sitemap URL (optional, I'll try to find it):
5. Target country and language (optional, I'll work it out from the keyword):
6. Article length in words (optional):
7. Brand name to end the meta title with (optional):
8. Anything else: tone, facts to include or avoid, pages not to link, rules to break (optional):
```

Items 1-3 are required. If the reply leaves any of them out, ask again for only those. Skip the intake only when the user has already given items 1-3 and says to go ahead without questions.

Use the answers this way: item 4 → `--sitemap`; item 5 → `serp --country/--lang` and `finalize --lang` (add `--loose` for inflected languages); item 6 → `brief --words`; item 7 → `--brand`; item 8 → user notes, which are absolute truth (step 1). When a note sets a rule aside, pass that check id to `--overrides`.

**3. Brief.**
```bash
python3 "$SKILL/tool/seo.py" brief --kw "main keyword" --related "related one|related two" --site example.com [--sitemap URL-or-file] [--words 1500]
```
Returns the related-keyword parts that must each appear once (Rule F), how many exact keyword uses each article length allows (Rule E), and up to 25 internal link candidates from the sitemap (Rule G). Only link to URLs from that list. Candidates marked "may target the main KW" would compete: never link them.

If the sitemap can't be fetched (the result shows `sitemap.error`, common in sandboxed environments), read the site's `/sitemap_index.xml`, `/sitemap.xml` or `/wp-sitemap.xml` with your own page-fetching tool, save the page URLs one per line to `work/sitemap.txt`, and pass `--sitemap work/sitemap.txt` to `brief` and `finalize`. If that fails too, ask the user for the sitemap link.

**4. Intent and SERP (Phase 1, Steps 1-2).** Decide the intent type and the search country as agents.md describes. Then:
```bash
python3 "$SKILL/tool/seo.py" serp "main keyword" --country gb --lang en > work/serp.json
```
This needs `SERPER_API_KEY` in the environment or a `.env` file. If it exits with code 2 (no key), search Google yourself and save the top 10 organic results as `work/serp.json`: `{"results":[{"url":"https://...","title":"..."}]}`. Tell the user if your search could not be run from the target country, because the top 10 may differ there.

**5. Competitors (Phase 1, Step 3).**
```bash
python3 "$SKILL/tool/seo.py" competitors work/serp.json > work/competitors.json
```
Gives each page's H2-H4 headings, table, list and FAQ counts and word count, ignoring nav, header, footer and sidebar. Pages that fail to fetch show an `error`; read those with your own browsing tool and fill in their entry by hand in the same format (see reference.md). Saved `.html` files can also be passed instead of URLs.

**6. Research (Phase 1, Step 4 and Rule R).** Merge all competitor headings, build the outline, and research every heading with web search, official sources first, each figure confirmed by 2+ independent sites. Write `work/research.json` in the format in [reference.md](reference.md). It feeds the structure and evidence checks.

**7. Write (Phases 2-3)** to `work/<slug>.md` in exactly this format, because the checker parses it:

```markdown
---
meta_title: "Main keyword ... (starts with the main KW, max 580px)"
meta_description: "Main keyword ... (starts with the main KW, max 680px)"
intent: comparison
---

# H1 title

Paragraph 1 (1-4 sentences, main keyword in the first 150 words).

Intent block right after paragraph 1 (see Rule A).

## H2 heading {#h2-heading}

Body. Internal link: [two to four words](https://example.com/page/).
```

- Every H2 has a unique `{#id}`. Every `#id` link must match a heading id.
- Markdown only: pipe tables, `1.` numbered lists for steps, `-` bullets. No raw HTML.
- `intent` is one of: `list`, `navigational`, `small-table`, `large-table`, `comparison`, `how-to`, `definition`, `transactional`, `tool`.
- Never use em dashes. `finalize` replaces any it finds with `-` and does not count them as a failure.
- Before writing, check the brief's density table: the exact main KW count must fit the band for the planned length. Rule D alone needs 2 exact uses (3 if the H1 contains the main KW), so very short articles cannot pass E_density; tell the user and ask whether to override it.

**8. Finalize (Phases 4-5).**
```bash
python3 "$SKILL/tool/seo.py" finalize work/<slug>.md --kw "main keyword" --related "related one|related two" \
  --site example.com [--sitemap work/sitemap.txt] --research work/research.json --competitors work/competitors.json
```
It replaces em dashes (and saves that back to the file), runs every check, renders clean HTML, and writes `out/<slug>/` (`.md`, `.html`, `report.json`, `report.md`) plus `out/<slug>.zip`. Exit code 0 means every hard check passes.

Each failure prints where it is: `at line 42 (Prices and features): "the quoted text"`. Fix **only** those spots by editing the file; never regenerate the whole article. Then run `finalize` again. After 2 fix rounds, stop and report what is still failing. `(evidence)` checks are research-quality warnings, not failures.

Useful options:
- `--overrides ID,ID`: a user note deliberately breaks that rule, so the check is reported as overridden (ids in [reference.md](reference.md)).
- `--brand "Site Name"`: the meta title ends with this brand suffix; it is ignored by META_title_words (still counted in the width).
- `--loose`: related-keyword parts may match inflected forms (laptop -> laptopa). Use for inflected languages.
- `--lang de`: the HTML `lang` attribute.

**9. Report** the zip path (send the zip to the user), word count, keyword count and density, meta title/description widths, the related-part ✓/✗ list, internal links used, SERP country and the 10 competitor URLs, research summary, and any failed or overridden checks with their locations.

## Check an existing article

```bash
python3 "$SKILL/tool/seo.py" check article.md --kw "main keyword" --related "a|b" --site example.com [--research research.json] [--no-sitemap]
```
Prints every check with pass/fail and failure locations. Writes nothing. Use `--json` for machine-readable output. The article needs the front matter above for the meta and intent checks.

## Reference

- [reference.md](reference.md): `research.json` and `competitors.json` formats, all check ids, how matching works, and every command option.
