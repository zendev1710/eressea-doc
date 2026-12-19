# AGENTS.md

Guidance for AI agents (and new contributors) working on this repository.

## What this project is

Documentation site for **Eressea**, a play-by-email strategy game. It is an
[MkDocs](https://www.mkdocs.org/) project using the
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme, built
through the `properdocs` CLI (a MkDocs wrapper installed from `requirements.txt`).

- Configuration: `properdocs.yml` (site config **and** the full navigation)
- Content: `docs/**/*.md`
- Published site: <https://zendev1710.github.io/eressea-doc/>
- Translations are coordinated through [Weblate](https://hosted.weblate.org/projects/eressea-doc/)

## Languages — which source wins

The site builds three languages: **English** (default), **French**, **German**.
Two different languages are authoritative, but for **different things**:

### 1. German (DE) = source of truth for *content*

The English and French pages are **derived from translations of the German
pages**. Translating game rules is error-prone: a mistranslation silently changes
how the game plays.

- When EN/FR and DE pages disagree about a **game rule, number, formula,
  probability or behaviour**, the **German page is correct**.
- Never "fix" a German page to match EN/FR. Fix EN/FR instead.
- If a rule must be changed, change the **German page first**, then propagate
  the change to FR and EN.
- The upstream community wiki (<https://wiki.eressea.de>) is the original German
  source; pages here often carry an `<!-- From https://wiki.eressea.de/... -->`
  provenance comment.

### 2. French (FR) = source of truth for *structure and organisation*

The French documentation is the **most complete and most refined** one: it has
more pages, richer content and a better thought-out organisation.

- When it comes to **which pages exist, how they are grouped, how the
  navigation is shaped, and what is explained where**, follow the **French
  documentation**.
- Structural improvements (new pages, reorganisation, navigation changes) are
  made in FR first and are then **back-ported to EN and DE**.
- A page that exists in FR but not in EN/DE is expected, not a bug — the other
  two languages are catching up.

In short: **DE tells you *what is true about the game*, FR tells you *how the
documentation is organised*.**

## File layout and i18n

The `mkdocs-static-i18n` plugin uses the **suffix** strategy
(`docs_structure: suffix` in `properdocs.yml`):

| Language | File                          |
|----------|-------------------------------|
| English  | `docs/<section>/<page>.md`    |
| French   | `docs/<section>/<page>.fr.md` |
| German   | `docs/<section>/<page>.de.md` |

- All three variants of a page must live **side by side in the same folder**
  and share the same base name.
- English files are the ones without a suffix; do not add a `.en.md` suffix.
- Current sections: `getting-started`, `world`, `economy`, `movement`, `skills`,
  `combat`, `magic`, `alchemy`, `orders`, `reference`, `tools`, `dev`, `system`,
  `scenarios`, `blog`.

## Navigation (`properdocs.yml`)

- The **`nav:` block at the end of the file** is the English navigation. It is
  **also used for French** (labels are translated through `nav_translations`).
- The **German language block carries its own full copy of `nav:`**, because the
  detailed orders must be sorted **by their German name** (`ARBEITE`,
  `ATTACKIERE`, …) instead of the English one.
  - Consequence: **any navigation change must be applied twice**, in the EN
    `nav:` and in the DE `nav:`. Both must list exactly the same pages.
- `nav_translations` (per language) maps English labels to FR/DE labels. When you
  introduce a **new label**, add it to *both* `nav_translations` blocks, otherwise
  the raw English label leaks into that language's menu.
- Labels that are proper nouns (order keywords, `Magellan`, `ECheck`, school
  names such as `Cerddor`) do not need translation.
- The navigation groups are documented by comments in the YAML:
  - `Getting-started` — onboarding, read once, in reading order
  - `World` — the world and what populates it
  - `Economy` — flows only: what is produced, extracted, spent, stored
  - `Infrastructure` — everything built with `MAKE`
  - `Reference` — lookup material: tables, lists, bestiary, scenarios
  - `Tools & Help` — tools, help, community, developer documentation

## Page conventions

- First line of every page is a cSpell locale marker:
  `# cSpell:locale en-GB`, `# cSpell:locale fr`, `# cSpell:locale de`.
- **Never write a relative link between two pages.** Any link from a page to
  another page must go through the `mkdocs-autorefs` plugin and use the
  reference syntax **`[text][id]`**. A path such as `../combat/war.md` breaks as
  soon as a file or a folder moves, and it does not resolve per language.
  - Exception: **images and other assets keep relative paths**
    (`../../assets/images/foo.png`) — `autorefs` does not manage them.
- The `id` is an explicit anchor declared immediately before the heading it
  belongs to. For a **new** anchor, spell it with the **English label** and add
  the language suffix in the translated variants, so the same anchor is written
  the same way in all three files:

  | Language | Anchor                |
  |----------|-----------------------|
  | English  | `[](){ #some-id }`    |
  | French   | `[](){ #some-fr-id }` |
  | German   | `[](){ #some-de-id }` |

  Example: `[](){ #potions-id }`, `[](){ #potions-fr-id }`,
  `[](){ #potions-de-id }`.

  Existing pages are **mixed** (some use the translated label with `-id`, e.g.
  `#alchimie-id`; some use the English label without a suffix): do **not**
  rename anchors while working on something else. They are public — other pages
  link to them and the anchors appear in the published URLs.
  - **Sole exception: the order (command) pages** under `docs/orders/`. They do
    **not** use `[](){ #… }` anchors; they are referenced through the `alias:`
    of their front matter, spelled differently in each language:

    | Language | `alias:` in front matter                 | Link written as       |
    |----------|------------------------------------------|-----------------------|
    | English  | `cmd-<order>` — `alias: cmd-move`        | `[text][cmd-move]`    |
    | French   | `cmd-<order>-fr` — `alias: cmd-move-fr`  | `[text][cmd-move-fr]` |
    | German   | `bef-<german-order>` — `alias: bef-nach` | `[text][bef-nach]`    |

    Note the German variant: it uses the **`bef-`** prefix (not `cmd-`) and the
    **German** order name (`bef-attackiere`, `bef-kaufe`, `bef-nach`), because
    the order keyword itself is translated. So a link is only valid in the
    language of the page it lives in — never link `[cmd-move]` from a German
    page, and never link `[bef-nach]` from an English or French one.
- Front matter carries a stable **`alias:`** (and sometimes `title:`), used by
  the `mkdocs-alias-plugin` and `mkdocs-autorefs` so that **internal links stay
  location-independent**. Use it as the page-level entry point; use an explicit
  anchor for anything a page is likely to link into.
- Tables use the `<div class="sortable" markdown="1">` wrapper when column
  sorting is wanted.
- Admonitions (`!!! note`, `!!! warning`), KaTeX formulas and the parchment-style
  lore dialogues are all available; see `markdown_extensions` in `properdocs.yml`.

## Commands

```sh
task install          # Python deps (requirements.txt) + npm dev tools
task run              # serve locally (properdocs serve)
task build            # build the site (properdocs build)
task lint             # markdownlint + cspell + markdown-link-check
task lint:md          # markdown only
task lint:spell       # spelling only
task lint:link        # links only (queries external sites)
```

Per-language variants exist: `lint:md-fr`, `lint:spell-de`, `lint:link-en`, and
`lint:md-on-changes` / `lint:spell-changes` / `lint:link-changes` which only
check files modified against `origin/main`.

## Things to be careful about

- **Do not move or rename files casually.** URLs are derived from the file
  path; moves require redirects (`redirect_maps` in `properdocs.yml`,
  `redirects.yml`) and break external links. Restructuring the *navigation*
  is cheap; restructuring the *folders* is not.
- **Never translate a game rule from EN to another language.** Consult the DE
  page (or the German wiki) and translate from it.
- Keep the three language variants of a page structurally comparable (same
  headings, same tables): this is an explicit project goal and it makes the
  translation work in Weblate much easier.
- `site/` is the build output (committed but regenerated); `generated/`,
  `.cache/` and `.venv/` are not sources.
- Linting is configured in `.markdownlint.yml`, `cspell.yml` (+ dictionaries in
  `.cspell/`) and `.markdown-link-check.json`.
