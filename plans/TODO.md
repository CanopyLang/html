# canopy/html — TODO

## Status: Production Ready (v1.0.0)

Direct port of Elm's html package. All modules complete: Html, Html.Attributes, Html.Events, Html.Keyed, Html.Lazy.

---

## Plans

- [Bug Fixes](bug-fixes.md) — Switch ~40 attributes from properties to attributes (from lydell/elm-janitor)
- [Features](features.md) — Html.Extra convenience functions
- [Tests](tests.md) — Test coverage improvements

## Code Quality

- [ ] Add doc comments to element functions that currently have minimal `{-|-}` comments

## References

- lydell/html (safe branch): elm/html PR #259 (+88/-66 lines in Html/Attributes.elm)
- elm-janitor/html stack-1.0.1: same property→attribute changes
- lydell's properties-vs-attributes.md documentation explaining the rationale
- NoRedInk adoption: exposed latent `Attribute.selected` bugs (stricter property diffing is correct)
