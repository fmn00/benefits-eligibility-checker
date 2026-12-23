# Accessibility report

Target: WCAG 2.1 level AA, the standard US state and local governments have to meet [under the ADA Title II rule](https://www.ada.gov/title-ii-web-rule/).

This is the developer's own report on a demo project. It is not a certification or a formal Accessibility Conformance Report (VPAT).

## What was tested, and how

| Check | How | Result |
|---|---|---|
| Automated rules for WCAG 2.0, 2.1 and 2.2, A and AA, plus best practice | axe-core on 18 screens and states, in every browser test run | No violations |
| Keyboard only | The test completes the Spanish checker with Tab, typing and Enter | Passes |
| Focus after an action | The test checks that results and error lists receive focus | Passes |
| Errors | Listed at the top, linked to each box, tied to it for screen readers. What was typed is kept | Passes |
| Small screens (1.4.10) | 8 pages at 320 pixels wide. Only data tables scroll sideways, inside their own area | Passes |
| Larger text (1.4.4) | Spanish checker at 200% text size | Passes |
| Language (3.1.1, 3.1.2) | Page language is set for English and Spanish. A Spanish letter inside an English page is marked as Spanish | Passes |
| Color (1.4.1) | Every result is also written in words | Read by hand |

## What was not tested

- No screen reader session (NVDA, JAWS, VoiceOver or TalkBack) has been done yet. Automated rules find only part of what a person would.
- No testing with people who use assistive technology.
- Windows high contrast mode, voice control and browser zoom of 400% were not checked by hand.
- The Spanish text has not been reviewed by a professional translator.
- The PDF made by "Print or save as PDF" is whatever the browser produces, and was not checked for tags.

A real public launch would need all five.
