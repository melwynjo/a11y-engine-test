# Ground truth: defects deliberately placed in test-page.html

Built 11 December 2026. A synthetic checkout page for a fictional bookshop.
This is NOT an audit of a real website. Every defect below was placed on purpose,
so the number each tool reports can be compared against a known answer.

## Group A: machine-checkable (a scanner has a deterministic rule)
| # | Defect | SC |
|---|---|---|
| A1 | `<img src="cover.jpg">` with no alt attribute | 1.1.1 |
| A2 | Grey #949494 on white, contrast 2.85:1 | 1.4.3 |
| A3 | Card number input has no programmatic label | 3.3.2 / 4.1.2 |
| A4 | `<html>` has no lang attribute | 3.1.1 |
| A5 | Link containing only an image with no alt, so no accessible name | 2.4.4 / 4.1.2 |
| A6 | Duplicate id="field" on two inputs | 4.1.1 |
| A7 | Data table with no th header cells | 1.3.1 |
| A8 | Heading level skips h1 to h3 | 1.3.1 |
| A9 | Postcode field labelled by placeholder only | 3.3.2 |
| A10 | `<marquee>` auto-moving content with no pause control | 2.2.2 |
| A11 | `<video>` with no captions track | 1.2.2 |

## Group B: present but needs a human to judge
| # | Defect | SC | Why a scanner cannot settle it |
|---|---|---|---|
| B1 | `alt="image1.png"` | 1.1.1 | The alt attribute exists. Only a human knows it describes nothing. |
| B2 | Link text "click here" | 2.4.4 | The link has an accessible name. Only a human knows it is meaningless out of context. |
| B3 | Visible label "Email address" but aria-label="Phone number" | 2.5.3 | Both strings exist; the mismatch is semantic. |
| B4 | `<div class="styled-as-heading">Payment details</div>` | 1.3.1 | Looks like a heading, is not marked up as one. No rule fires because nothing is wrong in the DOM. |
| B5 | Error identified by red text only, not associated with any field | 1.4.1 / 3.3.1 | The text exists and passes contrast. Only a human knows colour is the sole indicator. |
| B6 | `outline: none` removes the visible focus indicator on the skip link and Pay button | 2.4.7 | Requires rendering and judging focus visibility. |
| B7 | `role="button"` div with a click handler and no keyboard handler or tabindex | 2.1.1 | Partially detectable: some tools flag the missing tabindex, none confirms the key handler. |
| B8 | CSS flex `order` makes the visual order contradict the DOM order | 1.3.2 | Requires comparing rendered order against reading order. |

Expected outcome: a scanner finds most of Group A and essentially none of Group B.
