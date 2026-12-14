# Accessibility engine test fixture

Two synthetic pages used to compare what automated accessibility testing tools detect.

- `test-page.html` - a fictional bookshop checkout with **19 deliberately placed defects**: 11 that a scanner has a deterministic rule for, and 8 that need a human to judge.
- `control-page.html` - the same page with all 19 fixed. Same content, same layout. Anything a tool reports here is noise.
- `ground-truth.md` - the full defect list with the WCAG success criterion for each.

**These pages are broken on purpose.** They are test fixtures, not examples of good markup, and not a real shop. Do not copy anything here into a real site.

The control page is the part people skip. Without it you can only measure what a tool finds, never what it invents.

Published so that anyone reading the comparison these pages feed can inspect the method and disagree with it.
