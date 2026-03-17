# canopy/html — Features

- [ ] `nothing : Html msg` — Empty node (common pattern, avoids `text ""`)
- [ ] `viewIf : Bool -> Html msg -> Html msg` — Conditional rendering
- [ ] `viewMaybe : Maybe a -> (a -> Html msg) -> Html msg` — Render if Just
- [ ] `viewList : List a -> (a -> Html msg) -> Html msg` — Shorthand for List.map + div
- [ ] `static : Html Never -> Html msg` — Convert static HTML to any msg type
