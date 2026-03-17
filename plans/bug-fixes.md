# canopy/html — Switch Properties to Attributes

From lydell/elm-safe-virtual-dom (elm/html PR #259) and elm-janitor/html stack-1.0.1. Tightly coupled to the virtual-dom rewrite and required for proper SSR/virtualization.

---

## The Problem

~40 `Html.Attributes` functions use JS properties (via `stringProperty`) instead of HTML attributes. This causes multiple bugs:

- Properties can't be removed (e.g., can't unset `href` from `<a>`) — elm/html#228, #148
- Breaks virtualization/SSR (properties can't be enumerated from DOM; attribute names differ from property names) — elm/virtual-dom#122, #169
- `className` throws on SVG elements (read-only property) — elm/virtual-dom#144
- Properties like `href` resolve to full URLs, preventing correct diffing

## Changes Required

- [ ] **Switch ~40 attribute functions from `stringProperty` to `attribute`.** Key changes:
  - `class` → from `stringProperty "className"` to `attribute "class"` (fixes SVG crash)
  - `href` → from `stringProperty "href"` to `attribute "href"` (fixes URL resolution diff)
  - `for` → from `stringProperty "htmlFor"` to `attribute "for"`
  - `acceptCharset` → from `stringProperty "acceptCharset"` to `attribute "accept-charset"`
  - `id`, `title`, `accesskey`, `dir`, `lang`, `tabindex`, `src`, `action`, `method`, `enctype`, `name`, `placeholder`, `alt`, `type_`, `form`, `accept`, `target`, `download`, `media`, `rel`, `ping`, `preload`, `poster`, `kind`, `srclang`, `sandbox`, `wrap`, `cols`, `rows`, `max`, `min`, `step`, `pattern`, `width`, `height`, `scope`, `headers`, `align`, `cite`, `datetime`, `manifest` — all switch to `attribute`
- [ ] **Keep these as properties** (need DOM property semantics):
  - `value` — only way to control input value
  - `checked`, `selected`, `hidden`, `disabled`, `multiple`, `autofocus`, `autoplay`, `controls`, `loop`, `default`, `readonly`, `required`, `reversed`, `novalidate` — boolean properties that need removal semantics
- [ ] **Change `contenteditable`** from `boolProperty "contentEditable"` to `attribute "contenteditable" (if bool then "true" else "false")`
- [ ] **Change `spellcheck`** similarly to use attribute with explicit string value
- [ ] **Remove `downloadAs`** — it's a duplicate of `download`
