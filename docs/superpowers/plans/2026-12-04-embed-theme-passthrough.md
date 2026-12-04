# Embed Theme Passthrough Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let a merchant using `js-checkout` ask the embedded `/c/:id` frame to render in SUQO's
built-in dark palette, or in the merchant's own colours, by passing theme options to
`SuqoCheckout.mount()`/`configure()` or `data-suqo-*` attributes on the container — matching the
host-theming protocol the `frontend` repo's `feat/embed-dark-theme` branch just added on the
frame side.

**Architecture:** The frame (`frontend`, `src/lib/embed/theme.ts`, branch `feat/embed-dark-theme`,
not yet merged to `main`) reads six optional params off its own URL **hash** —
`theme=dark` (built-in dark palette, overrides everything else), or
`backgroundColor`/`textColor`/`borderColor`/`borderSelectedColor`/`primaryColor` (one 3- or
6-digit hex colour each) — and turns them into CSS custom properties before first paint. It
validates and contrast-guards everything itself; a value it rejects just falls back to its own
default. `js-checkout` currently builds that URL in one place, `buildUrl()` in
`public/suqo-checkout.js`, and only ever appends `parentOrigin` to the hash. This plan extends
`buildUrl()` and `mount()`'s option-reading to accept the same six names (opts / data-attrs /
`configure()` defaults, following the existing `origin`/`flow` precedence pattern) and append
them to the same hash, verbatim and URL-encoded, doing no validation of its own — that stays the
frame's job, which also means an older frame deployment without this feature just ignores the
extra params instead of breaking.

**Tech Stack:** Vanilla ES5, no deps, no bundler, no test framework (per
`docs/development.md`) — verified by `npm run check` (parses) and manually via `npm run demo`
against a `frontend` dev server checked out at `feat/embed-dark-theme`.

**Spec:** `frontend` branch `feat/embed-dark-theme`, specifically
`frontend/src/lib/embed/theme.ts` (the hash-param contract and validation rules) and
`frontend/docs/design-system.md`'s "Embed themes (`/c/:id`)" section (diff:
`git -C frontend diff origin/main...origin/feat/embed-dark-theme`). No separate written spec
exists; this plan's "Global Constraints" section is the contract extracted from that code.

## Global Constraints

- Six hash param names, exact spelling, matching `frontend/src/lib/embed/theme.ts`: `theme`,
  `backgroundColor`, `textColor`, `borderColor`, `borderSelectedColor`, `primaryColor`.
- `theme=dark` is the only recognised value and overrides all five colour params on the frame
  side — `js-checkout` must not special-case this; it only has to pass whatever string it's
  given.
- Colour values are passed through **verbatim, URL-encoded, unvalidated**. The frame hex-checks
  and contrast-guards; `js-checkout` must not duplicate that logic.
- `parentOrigin` keeps being the first thing appended to the hash, by the existing single
  assembly point in `buildUrl()` — do not add a second place that writes to the hash.
- ES5 only in `public/suqo-checkout.js` — no `const`/`let`/arrow functions/template literals
  (`docs/development.md`).
- `data-suqo-checkout` (verbatim custom URL) may already carry its own `#fragment`; theme params
  must join with `&` in that case, exactly like `parentOrigin` already does.
- `flow: 'redirect'` skips the iframe and the embed entirely (`mountRedirect` →
  `hostedCheckoutUrl`, a different route) — theme options are a no-op there and must not be
  threaded into it.
- `public/suqo-checkout.js` is the source of truth; `frontend/public/suqo-checkout.js` is a
  synced copy (`npm run sync`, checked by `npm run sync:check`). Every change here ends with
  both in sync.
- If the change touches anything the frame side depends on (it does: new hash params), update
  `docs/protocol.md` in the same change (`docs/development.md`, "Making a change", step 2).

## Review Focus

- **Empty/missing attribute value** (`data-suqo-theme=""`, or no attribute at all) must not
  inject an empty `theme=` or `backgroundColor=` param onto the URL — falsy values are skipped,
  same as the existing `sessionId`/`origin` reads.
- **A colour value containing `&`, `#`, or other URL-structural characters** (hand-typed HTML
  attribute, or a merchant building the string themselves) must not corrupt the hash or leak a
  second param — `encodeURIComponent` on every value, no exceptions.
- **`data-suqo-checkout="https://…#already-has-a-fragment"` combined with a theme attribute**
  must still join with `&`, not open a second `#`, reusing the existing `hashJoin` check rather
  than a new one.
- **`flow: 'redirect'`** with theme options set must render the hosted-checkout link exactly as
  it does today — no theme param anywhere in that URL, and no error.
- **Precedence** — per-`mount()`/`configure()` key `backgroundColor` beats
  `data-suqo-background-color` on the container beats a `configure()`-wide default — must match
  the already-documented `origin` precedence (README.md "Base URL resolution"), not a new rule.

---

## File Structure

| File | Responsibility |
|---|---|
| `public/suqo-checkout.js` | Add the six theme/colour reads (opts → attr → `configure()` default) into `mount()`'s `config` object and `defaults`; extend `buildUrl()`'s single hash-assembly point to append them; extend `configure()` to accept the six new keys. One file, as today — no new file. |
| `README.md` | Attribute table + "Programmatic" snippet + a new "Theming the embed" section. |
| `docs/usage.md` | Same additions, merchant-facing mirror of the README sections. |
| `docs/protocol.md` | Update the URL-shape line in §2's sequence diagram; add one short paragraph noting the frame owns validation. |
| `docs/development.md` | No structural change needed — its "Where to look next" table already points attribute/callback changes at the README. |
| `demo/index.html` | Two new commented-out example blocks (dark theme; custom colours), alongside the existing commented redirect example, for manual verification. |
| `frontend/public/suqo-checkout.js` | Synced copy — written by `npm run sync`, not edited by hand. |

---

### Task 1: Theme/colour passthrough in the loader

**Files:**
- Modify: `public/suqo-checkout.js`
  - `defaults` object (currently lines 110–135)
  - `buildUrl()` (currently lines 208–240)
  - `mount()`'s `config` object (currently lines 526–539)
  - `api.configure()` (currently lines 1185–1205)
- Test: manual, via `npm run demo` (no automated test framework in this repo —
  `docs/development.md` §"Making a change")

**Interfaces:**
- Produces: `buildUrl(opts)` now reads six additional optional string fields on `opts` —
  `theme`, `backgroundColor`, `textColor`, `borderColor`, `borderSelectedColor`, `primaryColor`
  — and appends any that are present (non-empty) to the returned `url`'s hash as
  `name=encodeURIComponent(value)`, joined with `&`, after `parentOrigin`.
- Produces: `mount()`'s internal `config` object gains the same six keys, resolved as
  `opts.<key> || container.getAttribute('data-suqo-<kebab-key>') || defaults.<key> || undefined`
  — identical precedence to the existing `origin` field.
- Produces: `SuqoCheckout.configure({ theme, backgroundColor, textColor, borderColor,
  borderSelectedColor, primaryColor })` sets the matching `defaults.*` field when the option is
  given (falsy values leave the default untouched, same as `options.flow` today).
- Produces: new `data-suqo-theme`, `data-suqo-background-color`, `data-suqo-text-color`,
  `data-suqo-border-color`, `data-suqo-border-selected-color`, `data-suqo-primary-color`
  attributes, read off the container exactly where `data-suqo-origin` is read today.

- [ ] **Step 1: Add the six fields to `defaults` (`public/suqo-checkout.js`, in the `defaults`
  object after `onIntent: null,`)**

```js
    theme: null,
    backgroundColor: null,
    textColor: null,
    borderColor: null,
    borderSelectedColor: null,
    primaryColor: null,
```

One line each, following the existing style/comment density of neighboring `defaults` fields
(a one-line comment only where the name alone doesn't explain it — these six don't need one,
since `README.md`'s new section will carry the explanation).

- [ ] **Step 2: Add a `THEME_HASH_PARAMS` list and an `appendThemeParams` helper above
  `buildUrl()`**

```js
  /** Exact names the frame's `src/lib/embed/theme.ts` reads off its own URL hash. */
  var THEME_HASH_PARAMS = [
    'theme',
    'backgroundColor',
    'textColor',
    'borderColor',
    'borderSelectedColor',
    'primaryColor',
  ]

  /**
   * Appends any of the six theme/colour params `opts` carries to `params`, verbatim and
   * URL-encoded. No validation here — hex-checking and contrast guards are the frame's job
   * (`theme.ts`); this script only has to get the string there intact.
   */
  function appendThemeParams(params, opts) {
    for (var i = 0; i < THEME_HASH_PARAMS.length; i++) {
      var key = THEME_HASH_PARAMS[i]
      var value = opts[key]
      if (value) params.push(key + '=' + encodeURIComponent(value))
    }
  }
```

- [ ] **Step 3: Use it in `buildUrl()`'s single hash-assembly point (replace the existing
  `hashJoin`/return block, currently lines 235–239)**

```js
    var hashJoin = url.indexOf('#') === -1 ? '#' : '&'
    var hashParams = ['parentOrigin=' + encodeURIComponent(window.location.origin)]
    appendThemeParams(hashParams, opts)
    return {
      url: url + hashJoin + hashParams.join('&'),
      flow: flow,
    }
```

Keep the comment above this block (the `parentOrigin`-in-the-hash rationale) as-is; it still
applies unchanged. `opts` here is the same `config` object `mount()` builds in Step 4, so these
fields must exist on it by the time `buildUrl` runs — falsy/absent ones are simply skipped by
`appendThemeParams`.

- [ ] **Step 4: Read the six fields into `mount()`'s `config` object (after the existing
  `origin:` line, currently line 538)**

```js
      theme:
        opts.theme || container.getAttribute('data-suqo-theme') || defaults.theme || undefined,
      backgroundColor:
        opts.backgroundColor ||
        container.getAttribute('data-suqo-background-color') ||
        defaults.backgroundColor ||
        undefined,
      textColor:
        opts.textColor ||
        container.getAttribute('data-suqo-text-color') ||
        defaults.textColor ||
        undefined,
      borderColor:
        opts.borderColor ||
        container.getAttribute('data-suqo-border-color') ||
        defaults.borderColor ||
        undefined,
      borderSelectedColor:
        opts.borderSelectedColor ||
        container.getAttribute('data-suqo-border-selected-color') ||
        defaults.borderSelectedColor ||
        undefined,
      primaryColor:
        opts.primaryColor ||
        container.getAttribute('data-suqo-primary-color') ||
        defaults.primaryColor ||
        undefined,
```

Do not thread any of these into `mountRedirect`'s params — it builds its URL from
`hostedCheckoutUrl(base, sessionId)`, a separate function this task does not touch, so the
no-op for `flow: 'redirect'` falls out automatically.

- [ ] **Step 5: Accept the six keys in `api.configure()` (after the existing `onIntent` line,
  currently line 1201)**

```js
      if (options.theme) defaults.theme = String(options.theme)
      if (options.backgroundColor) defaults.backgroundColor = String(options.backgroundColor)
      if (options.textColor) defaults.textColor = String(options.textColor)
      if (options.borderColor) defaults.borderColor = String(options.borderColor)
      if (options.borderSelectedColor) {
        defaults.borderSelectedColor = String(options.borderSelectedColor)
      }
      if (options.primaryColor) defaults.primaryColor = String(options.primaryColor)
```

Not latched (no "consumed once" behaviour) — same reasoning the existing comment gives for
`flow`: these are a property of the page, not a single checkout session.

- [ ] **Step 6: `npm run check`**

Run: `npm run check`
Expected: `suqo-checkout.js parses`

- [ ] **Step 7: Manual verification against a `frontend` dev server on `feat/embed-dark-theme`**

In a second terminal: `cd ../frontend && git checkout feat/embed-dark-theme && npm run dev`
(confirm it's serving on the port `demo/index.html`'s `data-suqo-origin` points at, or edit that
attribute to match).

In `js-checkout`: `npm run demo`, open `http://localhost:4500/demo/`.

- With a block carrying `data-suqo-theme="dark"`: open devtools, confirm the mounted
  `<iframe>`'s `src` ends in `#parentOrigin=…&theme=dark`, and that the frame renders in the
  dark palette from `theme.ts` (dark surface, white text, dark alert-info box).
- With a block carrying `data-suqo-background-color="#101010"`,
  `data-suqo-text-color="#FFFFFF"`, `data-suqo-border-selected-color="#00A86B"`,
  `data-suqo-primary-color="#00A86B"`: confirm the iframe `src` carries all four as separate
  `&`-joined hash params, and the frame applies them.
- With no theme attributes at all (the existing `my-payment-areaa` block): confirm the `src`'s
  hash is unchanged (`#parentOrigin=…` only) and the frame still renders its light defaults —
  no regression.

Expected: all three match.

- [ ] **Step 8: Manual verification of the five edge cases from "Review Focus"**

All five are cheap to check from the same demo page by editing `demo/index.html`'s attributes
and re-reading the mounted `<iframe>`'s `src` in devtools — no need to re-render the frame
visually for any of these:

- `data-suqo-theme=""` (empty) → `src`'s hash has no `theme=` at all, not `theme=`.
- `data-suqo-primary-color="#00A86B&evil=1"` → `src`'s hash shows
  `primaryColor=%2300A86B%26evil%3D1` as one opaque value, not a second `&evil=1` param.
- Temporarily set `data-suqo-checkout="https://<frontend-origin>/c/cks_tOV0ib1If#already=1"`
  alongside `data-suqo-theme="dark"` → `src` is
  `…#already=1&parentOrigin=…&theme=dark` (one `#`, `&`-joined), not a second `#`.
- Set `data-suqo-flow="redirect"` alongside `data-suqo-theme="dark"` → the block renders the
  hosted-checkout link exactly as it does with no theme attribute at all; inspect the link's
  `href` and confirm no `theme=` param appears anywhere in it.
- Set both `data-suqo-background-color="#101010"` on the container and
  `SuqoCheckout.configure({ backgroundColor: '#ffffff' })` in the page script → the attribute
  wins (`src` carries `backgroundColor=%23101010`), matching the documented `origin` precedence.

Expected: all five match.

- [ ] **Step 9: Commit**

```bash
git add public/suqo-checkout.js
git commit -m "feat: pass theme and host-colour hash params to the embed frame"
```

---

### Task 2: Documentation

**Files:**
- Modify: `README.md`
- Modify: `docs/usage.md`
- Modify: `docs/protocol.md`

**Interfaces:**
- Consumes: the six option/attribute names and the precedence rule from Task 1.

- [ ] **Step 1: `README.md` — "Declarative attributes" table (after the existing
  `data-suqo-checkout-block` row)**

Add six rows, one per attribute, each describing what it does and pointing at the new
"Theming the embed" section for the full contract (don't restate the hex/contrast rules in the
table — one line per row, same density as the existing rows).

- [ ] **Step 2: `README.md` — "Programmatic" code block**

Add the six keys as commented-optional lines inside the existing `SuqoCheckout.mount(...)`
example, grouped together with one short inline comment (e.g. `// optional — theme the embed,
see "Theming the embed" below`).

- [ ] **Step 3: `README.md` — new "Theming the embed" section**

Place it after "Programmatic" and before "Base URL resolution". Content: the three cases in
priority order (`theme=dark` overrides everything; otherwise the five colour params apply
whichever are given; otherwise SUQO's light defaults), the accepted colour format (3- or
6-digit hex, with or without a leading `#` — match what `theme.ts` accepts), that invalid
values are silently dropped by the frame (not an SDK error), that this only affects the
embedded iframe and is a no-op under `data-suqo-flow="redirect"`, and that it degrades safely
against a `frontend` deployment that doesn't yet understand these params (unknown hash params
are simply ignored, so shipping this SDK change ahead of the frontend rollout is safe).

- [ ] **Step 4: Mirror Steps 1–3 into `docs/usage.md`**

Same content, in `docs/usage.md`'s "Declarative attributes" and "Programmatic API" sections,
plus a "Theming the embed" section placed the same way relative to those two (see the file's
existing heading order via `grep -n "^##" docs/usage.md`). This file is the merchant-facing
mirror of the README per `docs/development.md`'s repo-layout table — keep the two in sync.

- [ ] **Step 5: `docs/protocol.md` — update the sequence diagram's URL line (§2, currently
  `└─ iframe  src = <origin>/c/cks_…#parentOrigin=<encoded merchant origin>`)**

```
   └─ iframe  src = <origin>/c/cks_…#parentOrigin=<encoded merchant origin>
                                     [&theme=dark | &backgroundColor=…&textColor=…&…]
```

Immediately below the diagram (or as a new short paragraph near it), note that the bracketed
params are optional, host-supplied, and validated entirely on the frame side
(`frontend/src/lib/embed/theme.ts`) — this script never inspects or rejects a colour value.

- [ ] **Step 6: Commit**

```bash
git add README.md docs/usage.md docs/protocol.md
git commit -m "docs: document the embed theme/colour hash params"
```

---

### Task 3: Demo examples

**Files:**
- Modify: `demo/index.html`

**Interfaces:**
- Consumes: the six attribute names from Task 1.

- [ ] **Step 1: Add two new commented-out example blocks**, placed next to the existing
  commented `data-suqo-flow="redirect"` example (lines 98–107), following that example's
  pattern (an `<h2>` + explanatory `<p>` + a commented `<div class="block" …>`):

  - One showing `data-suqo-theme="dark"` on its own.
  - One showing the five colour params together (`data-suqo-background-color`,
    `data-suqo-text-color`, `data-suqo-border-color`, `data-suqo-border-selected-color`,
    `data-suqo-primary-color`), with the same sample hex values Task 1's manual verification
    used.

  Each needs its own distinct container id (not `my-payment-areaa`, which the page's script
  already mounts via `configure({ elementId })`) and its own `data-suqo-checkout-session-id` —
  reuse the existing demo session id (`cks_tOV0ib1If`) and `data-suqo-origin` value already on
  the page, since these are examples to uncomment one at a time, not simultaneously-mounted
  blocks.

- [ ] **Step 2: Commit**

```bash
git add demo/index.html
git commit -m "docs: add commented dark-theme and custom-colour demo examples"
```

---

### Task 4: Sync to `frontend` and final check

**Files:**
- Modify: `frontend/public/suqo-checkout.js` (generated — do not hand-edit)

**Interfaces:**
- Consumes: the finished `public/suqo-checkout.js` from Task 1.

- [ ] **Step 1: Sync**

Run: `npm run sync`
Expected: `[sync] wrote <path>/frontend/public/suqo-checkout.js`

- [ ] **Step 2: Verify the two copies match**

Run: `npm run sync:check`
Expected: `[sync] frontend/public/suqo-checkout.js is up to date`

- [ ] **Step 3: Commit the synced copy in the `frontend` repo**

```bash
cd ../frontend
git add public/suqo-checkout.js
git commit -m "chore: sync suqo-checkout.js (theme/colour hash passthrough)"
```

This commit lands on whatever branch `frontend` currently has checked out — if Task 1's manual
verification (Task 1 Step 7) left it on `feat/embed-dark-theme`, this commit joins that branch,
which is almost certainly what's wanted since that's the branch that actually reads these new
params; confirm with whoever owns that branch before pushing.
