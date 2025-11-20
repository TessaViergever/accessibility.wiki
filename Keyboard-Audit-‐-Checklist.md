
**Perform comprehensive keyboard-only testing of the website** (this is critical). Do this on every critical flow and major component.

**How to test:**

1. Put mouse aside. Use **Tab / Shift+Tab** to move, **Enter/Space** to activate, **Arrow keys** for menus/radios, **Esc** to dismiss.
1. Use `Tab` to move focus throughout the entire page, from start to end. Then use `Shift+Tab` to move focus through the entire page, in reverse order.

   - Specifically check the focus of the first items in the page:
     - Is there a Skip Link to move focus to the main content?
       - Contributes to [RGAA 12.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.7)
       - Report problems under the [WCAG SC 2.4.1](https://nldesignsystem.nl/wcag/2.4.1/) when there is no Skip Link to focus the main content, or if it doesn't work.
       - Report problems under the [WCAG SC 3.2.3](https://nldesignsystem.nl/wcag/3.2.3/) when some pages have this Skip Link, but others don't.
   - Some user interface elements are supposed to be one "tab stop" for the entire group. For example: Radio Group, Tabs. Form controls like Select and Combobox have options that should not be focusable individually. <!-- TODO: How to report issues when these elements are individually focusable? -->
   - Every time you come accross a new visual design for the focus state, follow the steps below to check if the design is accessible.
   - Contributes to [RGAA 12.9](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.9)
   - Report problems under the [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/) when focus cannot be moved to a user interfac element that is supposed to be focusable.
   - Report problems under the [WCAG SC 2.1.2](https://nldesignsystem.nl/wcag/2.1.2/) when focus cannot be moved to the previous element.

1. Confirm a **visible focus indicator** is present and is conforming.

   - When the focus indictor is not visible:
     - Report problems under the [WCAG SC 2.4.7](https://nldesignsystem.nl/wcag/2.4.7/)
     - This contributes to [RGAA Test 10.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#10.7)
   - Consider if the focus indicator design meets the requirements:
     - For RGAA it is sufficient if the browsers native focus indicator is used.
     - For RGAA the difference between focused and not-focused state must have at least 3:1 contrast somewhere. <!-- TODO: Find a tool that helps test these focus ring guidelines -->
       - This contributes to [RGAA Test 3.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#3.3)
     - Report problems under [WCAG SC 1.4.1](https://nldesignsystem.nl/wcag/1.4.1/) when only a change color is used to indicate focus, but there isn't sufficient change in contrast.
       - This contributes to [RGAA Test 3.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#3.1)
     - Optional: For NL Design System the WCAG Level AAA [WCAG SC 2.4.13](https://nldesignsystem.nl/wcag/2.4.13/) must be tested:
       - The focus indicator must meet contrast guidelines that are difficult to test.
       - Report problems under the [WCAG SC 2.4.13](https://nldesignsystem.nl/wcag/2.4.13/)

1. Validate **focus order** follows the visual/logical order.

   - Report problems under the [WCAG SC 2.4.3](https://nldesignsystem.nl/wcag/2.4.3/)

1. For **modals/overlays**: focus moves into the dialog, is **trapped** inside while open, and returns to the trigger on close; background is inert.
1. For **menus, tabs, accordions, carousels**: keyboard patterns match WAI-ARIA Authoring Practices (e.g., arrow keys move between tabs; Home/End jump to first/last).
1. **Skip links** appear and work.

   - Report errors under [WCAG SC 2.4.1](https://nldesignsystem.nl/wcag/2.4.1/)
   - Report errors for skip links that don't work with keyboard under [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/) as well.

1. **Error handling**: submitting invalid forms moves focus to the error summary or the first invalid field; errors are announced (also check aria-describedby).
1. Test custom components like date pickers, autocomplete, and complex widgets for proper keyboard support.

---

Once you have tested this a web page for keyboard support, set the column "Audit Keyboard" to "Done" for this page.

---

Create GitHub sub-issues in this ticket for all keyboard issues you find during this process. Close those sub-issues once they've been incorporated in the report.


## Checklist

# Test checklist Savi + Tessa

## Progress My Profile settings
* Logged in
* Savi in Firefox
* Tessa in Chrome
* 100% + 400%

**Perform comprehensive keyboard-only testing of the website** 
_⚠️  This is critical: do this on every critical flow and major component._

🔎  **How to test:** 
* Put the mouse aside (use only keyboard)
* Use `Tab / Shift+Tab` to move
* Use `Enter/Space` to activate
* Use `Arrow keys` for menus/radios
* Use` Esc` to dismiss

#

**Focus** 

🔎   Use `Tab` to move focus throughout the entire page, from start to end. Then use `Shift+Tab` to move focus through the entire page, in reverse order.

- [x] Check the focus of the first items in the page | [RGAA 12.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.7)
     - Is there a Skip Link to move focus to the main content?
       _📝 No Skip Link to main content? Skip Link that doesn't work? = Report under [WCAG SC 2.4.1](https://nldesignsystem.nl/wcag/2.4.1/)_ 
       _📝 Inconsistency in Skip Link use between pages = report under [WCAG SC 3.2.3](https://nldesignsystem.nl/wcag/3.2.3/)_ 

   - Some elements are supposed to be one "tab stop" for the entire group. 
💡 _For example: Radio Group, Tabs. Form controls like Select and Combobox have options that should not be focusable individually._ 
📝  _Report issues under ..._ <!-- TODO: How to report issues when these elements are individually focusable? -->
→ is dit een handige plek om dit stukje neer te zetten? 

   - Every time you come across a new visual design for the focus state, follow the steps below to check if the design is accessible.
→ welke stappen below?
   - Contributes to [RGAA 12.9](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.9)
→ op welke is deze RGAA precies van toepassing? Dan kan ik 'm specifiek bij dat stukje zetten, is me nu onduidelijk waar deze bij hoort.
   - 📝  _If focus can not be moved to an element that is supposed to be focusable = Report under [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/)_ 
   - 📝 _If focus can not be moved to previous element = Report under [WCAG SC 2.1.2](https://nldesignsystem.nl/wcag/2.1.2/)_ 

**Focus indicator** 

- [x] Confirm if a visible focus indicator is present and is conforming | [RGAA Test 10.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#10.7)
 📝 _Focus indictor not visible = Report under [WCAG SC 2.4.7](https://nldesignsystem.nl/wcag/2.4.7/)_
→ misschien aanvullende info over wanneer het voldoende is (op 1 component/op allemaal? welke richtlijnen voor conforming?)
→ verschillende kleuren focus ring
→ niet alle focus rings hebben goed contrast - is al issue

- [x] Consider if the focus indicator design meets the requirements | [RGAA Test 3.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#3.3)
     - For RGAA it is sufficient if the browsers native focus indicator is used.
     - For RGAA the difference between focused and not-focused state must have at least 3:1 contrast somewhere. <!-- TODO: Find a tool that helps test these focus ring guidelines --> | [RGAA Test 3.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#3.1)
 📝 _Only a color change is used to indicate focus, but the contrast is not sufficient = Report under [WCAG SC 1.4.1](https://nldesignsystem.nl/wcag/1.4.1/)_ 

     - ⭐ Optional: For NL Design System the WCAG Level AAA [WCAG SC 2.4.13](https://nldesignsystem.nl/wcag/2.4.13/) must be tested:
       - The focus indicator must meet contrast guidelines (difficult to test).
       📝 _Report problems under the [WCAG SC 2.4.13](https://nldesignsystem.nl/wcag/2.4.13/)_

→ niet alle focus rings hebben goed contrast met bg - is al issue

**Focus order** 

- [x] Validate if focus order follows the visual/logical order.
📝 _Report problems under [WCAG SC 2.4.3](https://nldesignsystem.nl/wcag/2.4.3/)_
→  evt. extra - [ ] voor items die ook op 400% zoom getest moeten worden?


**Focus traps**
- [x] For modals/overlays: focus moves into the dialog, is trapped inside while open, and returns to the trigger on close; background is inert.

- [x] For menus, tabs, accordions, carousels: keyboard patterns match WAI-ARIA Authoring Practices (e.g., arrow keys move between tabs; Home/End jump to first/last).
→ linkje naar uitleg? uitleg provided is voor mij niet voldoende.

**Skip Links**
- [x] Check if Skip Links appear and work.
_📝 Any errors = report under [WCAG SC 2.4.1](https://nldesignsystem.nl/wcag/2.4.1/)
📝  Skip links that don't work with keyboard = report under [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/) as well._
→ skip link komt 2x in de lijst voor en met verschillende WCAG? - even extra naar kijken
→ die andere gaat wel specifiek over skip to main content (er kunnen natuurlijk meer skip links zijn)

**Error handling**
- [x] Check if submitting invalid forms moves focus to the error summary or the first invalid field and that errors are announced (also check `aria-describedby`).
→ wat houdt de aria described by check in? Wat moet je checken: is deze er? Is deze juist gebruikt? Wat is juist gebruik? Wat als deze niet juist gebruikt is?
→ is het handig om een SR test te zetten bij de focus checks?

- [ ] Test custom components like date pickers, autocomplete, and complex widgets for proper keyboard support.
→ wat is proper keyboard support. Meer info nodig?

#

- [ ] Create a comment for each page from the sample that needs to be keyboard tested to track the testing progress
- [ ] Once you have tested this web page for keyboard support, set the column "Audit Keyboard" to "Done" for this page.
- [ ] Create GitHub sub-issues in this ticket for all keyboard issues you find during this process. Close those sub-issues once they've been incorporated in the report.

#

Checklist Robbert:
→ sommige punten die hier staan zie ik niet specifiek terug in de lijst hierboven uit het document, hoe kunnen we deze integreren? Welke WCAG horen erbij? Is er meer info nodig? SR audit heeft bijv. een aparte audit issue, moet je dan niet daar met SR testen?

- [ ] Open page with screenreader, and control only using keyboard

- [x] Check in 400% zoom
→ die heb ik niet zien staan in de info van hierboven

- [x] Check in 100% zoom
→ die heb ik niet zien staan in de info van hierboven

- [x] Use Tab to move focus throughout the entire page, from start to end.
→ heb ik in checklist verwerkt.

- [x] Then use Shift+Tab to move focus through the entire page, in reverse order.
→ heb ik in checklist verwerkt

- [x] Is there a Skip Link to move focus to the main content?
→ heb ik in checklist verwerkt

- [x] Check for user interface elements that are supposed to be one "tab stop" for the entire group.
→ in checklist verwerkt

- [x] Check if there is a browser default focus outline

- [x] Check if you come across a new visual design for the focus state
→ is dit een aparte check: if yes, wat doen we dan als we dit tegenkomen. Deze heb ik in checklist verwerkt maar daar ook de vraag wat precies de bedoeling is. 

- [x] Check for focus traps
→ in checklist verwerkt

- [x] Expand and open all the things, then close them
→ te vaag omschreven denk ik, meer info zou handig zijn. Waar kan ik deze in het doc verwerken? En wat houdt het precies in?

- [x] Validate focus order follows the visual/logical order.
→

- [x] Check logical focus order when a script moves the focus around the page
→