# Framework Critique

1. **Observation:** The framework has no styles for a navigation list structure. **Impact:** Header links would rely on inconsistent browser list and spacing behavior. **Fix:** Framework — add reusable navbar component styles.
2. **Observation:** The framework components were not applied in the original HTML. **Impact:** Buttons, cards, and alerts fall back to browser styling instead of showing a consistent framework design. **Fix:** Site — add framework component classes to the intended elements.
3. **Observation:** Native form controls have no framework-specific component styles. **Impact:** Inputs, selects, and textareas look inconsistent across browsers. **Fix:** Framework — style form controls and labels as reusable elements.
4. **Observation:** The table is not wrapped in a framework scroll component. **Impact:** The repair table can overflow at narrow widths. **Fix:** Framework — provide a scroll wrapper and table variant; Site — apply that variant to this table.
5. **Observation:** The location notice is plain paragraph text. **Impact:** It has no clear visual priority or warning semantics. **Fix:** Site — apply the framework alert component and warning variant.
6. **Observation:** The native FAQ accordion has no framework treatment. **Impact:** The questions may look inconsistent and lack a visible component style. **Fix:** Framework — provide reusable accordion styles for `details` and `summary`.
7. **Observation:** The framework utilities were not used in the original page. **Impact:** Small layout and text decisions do not demonstrate or reuse the utility layer. **Fix:** Site — use utilities such as `flex`, `mt-lg`, and `text-muted` for general intent.
