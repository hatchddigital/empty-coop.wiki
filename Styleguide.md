This is in note form for now, just need to get it all down!

- 4 spaces / 1 tab to indent.
- No unnecessary nesting. Where possible within modules, use child classes instead (BEM style).
- Mixins and placeholders first. Regular styles to follow.
- Single quotes.
- Space after colon in all prop/value pairs.
- No 0 before decimal point in numbers.
- Media queries separately for all major rule blocks within modules.
- Styles to follow a specific order, by property type rather than alphabetical.
- Use `@extend` wisely.
- Use ids only on main page elements, like header/footer/content area. Use classes for everything else.
- Use WAI-ARIA roles, not as style hooks but in addition to classes/ids.
- Use Sassdoc-style comments on non-rendered code (functions, mixins and placeholders).
- Use c-style comments on code that will render (regular css code). These should follow the doc-block style.
- For bunches of variables that belong together, consider using a map to namespace them properly.
- Don't over-declare ( `.hey{...}` not