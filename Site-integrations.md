# How to add a new site integration

This extension injects a small Servarr search icon into third-party sites (IMDb, TMDb, Trakt, etc.). When clicked, it sends a search term (optionally with an ID prefix like `imdb:` or `tmdb:`) to the user’s chosen Servarr app (Sonarr, Radarr, Lidarr, Readarr).

Integrations are defined entirely in **`content_script.js`** in a top-level `integrations` array. Each entry describes:

- **where** on the web it should activate (`match`)
- **which Servarr app** to target (`defaultSite` or `rules`)
- **where to read a search term** in the page (`search`)
- **where to place the icon** in the DOM (`icon`)
- a few **optional helpers** (`where`, `deferMs`)

There’s also a simple registry in **`core.js`** that lists integrations in the settings UI (id, name, logo, enabled flag).

---

## 1) Add the integration entry (content_script.js)

Open `content_script.js` and add a new object to the `integrations` array. A minimal, practical template looks like this:

```js
{
  id: 'yoursite',               // must match the entry you’ll add in core.js
  // EITHER pick a fixed Servarr app:
  defaultSite: 'sonarr',        // 'sonarr' | 'radarr' | 'lidarr' | 'readarr_ebook' | 'readarr_audiobook'
  // OR route dynamically via rules (see §2):

  // Only run on matching URLs (simple substring test)
  match: {
    terms: ['yoursite.example.com/path'],         // page URL(s) that trigger this integration
    // optional: more precise page type match using a DOM read
    containerSelector: 'meta[property="og:type"]',// jQuery selector
    attribute: 'content'                          // 'text' or an attribute name like 'href', 'content', 'title'
  },

  // Find the element(s) that contain the search term (the “thing” to send to Servarr)
  search: {
    containerSelector: 'h1.title',                // each match gets an icon
    selectorType: 'text',                         // 'text' or an attribute name like 'href'
    modifiers: [                                  // optional transforms, applied in order
      // { type: 'replace', from: 'prefix ', to: '' },
      // { type: 'regex-match', pattern: /(?<search>tt\d{5,10})/i },
      // { type: 'prepend', var: 'imdb:' }
    ]
  },

  // Where to visually place the icon
  icon: {
    containerSelector: 'h1.title',                // where to insert the <a><img/></a>
    locator: 'prepend',                           // 'prepend' or 'append'
    // optional wrapper if the target can’t contain anchors or needs extra structure:
    // wrapLinkWithContainer: '<div class="slot"></div>',
    imgStyles: 'width: 28px; margin: -4px 10px 0 0;'
  },

  // Optional gate(s) that must pass before we inject:
  // e.g., ensure og:type == video.tv_show
  // where: [{ selector:'meta[property="og:type"]', attribute:'content', operator:'eq', value:'video.tv_show' }],

  // Optional delay for slow SPAs to let content render (Trakt, etc.)
  // deferMs: 2000
}
```

### How each piece works

- **`match.terms`** — simple URL substring checks; integration runs only if at least one term is present in `window.location.href`.
- **`match.containerSelector` + `match.attribute`** — further disambiguation (e.g., check `meta[property="og:type"]` equals `video.movie`). This value is also used by **rules** (see next section).
- **`defaultSite`** — if present, all icons target that Servarr app. If omitted, **rules** decides per page whether to use Sonarr vs. Radarr, etc.
- **`search.containerSelector`** — each matched element produces one icon (unless deduped). The extension extracts the term with `selectorType`:
  - `'text'` reads `$(el).text()`
  - any other string is treated as an attribute name (`href`, `content`, `title`, `data-*`)
- **`search.modifiers`** support three transforms:
  - `replace` — lower-cases, then `.replace(from, to)` and `.trim()`
  - `regex-match` — must provide a regex with a **named capture** group `(?<search>...)` to extract the final text/ID
  - `prepend` — adds a prefix like `'imdb:'` or `'tmdb:'` before the extracted term
- **`icon`** — defines where the `<a>` is inserted and how the 16–40px Servarr app image is styled; the code will create the link and image for you.

### What the extension builds & clicks do

When a target element is processed, the extension:

1. Extracts the search term, applies modifiers, normalizes whitespace, URL-encodes it (with a small tweak to keep `:` intact).  
2. Builds the destination like:

```
{site.domain}{site.searchPath}{searchTerm}
```

3. Injects an `<a target="_blank">` with the Servarr icon into your `icon.containerSelector` (prepend or append). If the user toggled **Custom icon position** in settings, the extension can render a floating/anchored CTA instead, using `injectedIconConfig`.

---

## 2) (Optional) Route to different Servarr apps with `rules`

If your site can be either TV *or* Movies (e.g., IMDb), omit `defaultSite` and add a `rules` array:

```js
rules: [
  { siteId: 'sonarr', match: { pattern: /(tv_show|other)/i,  operator: 'eq' } },
  { siteId: 'radarr', match: { pattern: /(movie|other)/i,    operator: 'eq' } }
]
```

- The code reads a **single** `matchValue` from `match.containerSelector`/`match.attribute` and tests each rule’s `pattern` against it.
- Special case: if the value contains `'other'` on IMDb, both Sonarr and Radarr icons can appear.
- Examples: IMDb, TMDb, TVDB route to Sonarr vs Radarr using these patterns.

---

## 3) (Optional) Gate with `where` conditions

Add a `where` array to assert page-level conditions must be true before injecting.

```js
where: [
  { selector:'meta[property="og:type"]', attribute:'content', operator:'eq', value:'video.tv_show' }
]
```

If any condition fails, the integration is skipped.

---

## 4) Handling slow SPAs

If the page content renders late (e.g., Trakt), set a small delay:

```js
deferMs: 1000
```

---

## 5) Preventing double-injection

The script skips elements already tagged with `data-servarr-icon` or a “completed” attribute. Nothing extra required.

---

## 6) Add the integration to the settings registry (core.js)

Add an entry to `defaultSettings.integrations` in `core.js`:

```js
{
  id: 'yoursite',
  name: 'Your Site',
  image: 'yoursite.png',
  enabled: true
}
```

---

## 7) Testing & debugging

- Turn on **Debug** in settings to see logs.
- Adjust `searchInputWaitForMs` / `searchInputMaxAttempts` in settings if needed.
- Add `deferMs` for dynamic pages.

---

## 8) Real, working examples

- **IMDb**: routes via `og:type`, extracts `tt…`, prepends `imdb:`.
- **TMDb**: uses ID from canonical URL with `tmdb:` prefix.
- **Trakt**: uses `deferMs` to wait for SPA.
- **MusicBrainz**: regex-replaces `href` with `lidarr:` ID.
- **BetaSeries/Prime Video**: uses `where` conditions.

---

## 9) Tips for robust integrations

- Prefer IDs (`imdb:tt…`, `tmdb:…`) instead of raw titles.
- Mind case-sensitivity in `replace`.
- Use `wrapLinkWithContainer` if needed.
- Remember: users can override icon position.

---

## 10) Pull request checklist

- [ ] Added entry in `content_script.js > integrations`
- [ ] Added entry in `core.js > defaultSettings.integrations`
- [ ] Tested pages load with correct icons
- [ ] Debugged in console
- [ ] Added logo image to repo
- [ ] Create your pull request against the `staging` branch

---

### Appendix: How search terms are sent

- Destination site is taken from user’s **Sites** settings (`core.js`).
- Query is appended after `searchPath`.
- On Servarr search page, input is auto-populated or simulated with typing if needed.
