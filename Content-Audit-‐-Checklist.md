- Consume the content of each page.

  - Open the web page and display the Developer Tools side-by-side, so it is convenient to read the content and inspect the HTML code at the same time.
  - Optional: right-click the element with the main content, and click "Expand recursively", to be able to see all HTML elements at a glance.
  - Read the whole page in a logical order, while continously using "Inspect element" in the context menu, to find the relevant HTML in the Developer Tools.
  - The main thing to check for semantic HTML elements, is the appropriate use of the following HTML elements:

    - CSS selector: `h1, h2, h3, h4, h5, h6, p, ul, li, ol, dl, dd, dt, table, thead, tbody, tfoot, tr, td, th, caption, figure, img, header, footer, nav, footer`. <!-- TODO: search and form, although they are not part of RGAA -->
    - Note: there are alternative types of mark-up that are okay too.

    - When you come accross a `table` that is used as "layout table":

      - Optional, for RGAA: Check that the HTML doesn't use any HTML semantics that are inappropriate for layout tables.

        - Basically only `table`, `tbody`, `tr` and `td` are allowed.
        - Inappropriate HTML to look out for:

          - attributes: `summary`, `scope`, `headers`, `axis`, `role="rowheader"`, `role="columnheader"`, `role="cell"`, `role="row"`.
          - elements: `<caption>`, `<th>`, `<thead>`, `<tfoot>`

        - Optional, for RGAA: report problems under [RGAA 5.8](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.8)
        - In practice, `<td>` and `<th>` would not be a WCAG violation for other testing methods, since elements like `td`, `th` only have the implied `cell`, `columnheader` and `rowheader` roles when they are inside a `<table>` element without `role="presentation"`.

      - Check that table does not have a `table` role, using `role="presentation"` or `role="none"`.
        - Report errors under [WCAG SC 4.1.2](https://nldesignsystem.nl/wcag/4.1.2/) when a layout table has the `table` role, which would be inappropriate.
        - Optional, for RGAA: report problems under [RGAA 5.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.3)
      - Check the table's contents in order, cell by cell, row by row. For a `x` by `y` grid it is probably simple to judge. For more complex tables, using `rowspan` or `colspan`, using a screen reader might help you judge the table.
        - Report errors under [WCAG SC 1.3.2](https://nldesignsystem.nl/wcag/1.3.2/) when the sequence of content is not logical.
        - Optional, for RGAA: report problems under [RGAA 5.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.3)

  - After reading a section, consider if the heading of the section was relevant.

    - Report errors under [WCAG SC 2.4.6](https://nldesignsystem.nl/wcag/2.4.6/)

  - When you come accross a Heading, check if it is marked up correctly

    - Report errors under [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/)

  - When you come accross a Quote or a Blockquote, check if it is marked up correctly

    - [RGAA 9.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#9.4)
    - Report errors under [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/)

  - When you come accross a [Unordered List](https://nldesignsystem.nl/unordered-list/) or [Ordered List](https://nldesignsystem.nl/ordered-list/), check if it is marked up correctly

    - [RGAA 9.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#9.3)
    - Bonus points: if the list is a partial list, does it have `aria-setsize` and `aria-posinset`?

  - When you come accross a [Description List](https://nldesignsystem.nl/description-list/), check if it is marked up correctly

    - [RGAA 9.3.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#9.3.3)

  - When you com accross a [Link](https://nldesignsystem.nl/link/) inside surrounding text:

    - When the link does not have the typical text underline design, [perform RGAA test 10.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#10.6).
    - When the link looks exactly like the surrounding content, report a "Best practice" to improve the design. This situation passes WCAG SC 1.3.1 and 1.3.2 because no additional information is conveyed by presentation or color, but it is definitely undesirable. <!-- TODO: Refer to best practices for designing a Link in NL Design System -->

  - When you come accross a Table:

    - If there is a table summary:

      - Is the summary relevant?
      - [RGAA 5.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.2)

      <!-- TODO: Should this really be reported under SC 1.3.1, as RGAA implies, or elsewhere? -->

    - If there is a title for the table:

      - Is the title correctly associated with the table in HTML?

        - [RGAA 5.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.4)
        - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), because the info is not programmatically determinable

      - Is the title relevant?
        - [RGAA 5.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.5)
        - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), because the programmatically determinable info is incorrect

    - Are header cells marked up correctly? Basically: is `<th>` used instead of `<td>` for header cells?

      - [RGAA 5.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.6)
        - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), because the header cells are not programmatically determinable info
        - Report problems under the [WCAG SC 4.1.2](https://nldesignsystem.nl/wcag/4.1.2/) too, because the `cell` role is used incorrectly where `rowheader` or `columnheader` would be appropriate.

    - Is each data cell associated with the relevant header cells?

      - Basically, each `<th>` should either be `<th scope="row">` or `<th scope="col">`.
      - There are other ways that are rarely used, such as: `<td headers="...">`, `<th role="rowheader">` and `<th role="columnheader">`.
      - [RGAA 5.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.7)
      - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), because the header cells are not programmatically determinable info.

    - Optional, for RGAA: is it a complex table?

      - Does it have a summary, and the summary have the correct markup?

        - [RGAA 5.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#5.1)
        - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/) when the markup is incorrect

  - When you come accross "cryptic content" (ASCII art, emoticon, etc):

    - Check if there is a text alternative
      - [RGAA 13.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.5)
    - Check if the text alternative is relevant
      - [RGAA 13.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.6)

  - When you come accross content in right-to-left scripts inside left-to-right content, check if the text direction is correctly configured in HTML as right-to-left. For example: Arabic and Hebrew — and there are many others.

    - If you are unsure if script is right to left, check the table of right-to-left [How many people use right-to-left scripts?](https://www.w3.org/International/questions/qa-scripts#how-many-people) in the [Languages using right-to-left scripts by the W3C Internationalization Activity].
    - [RGAA test 8.10](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#8.10)

  - Also the other way around: when you come accross content in left-to-right scripts inside right-to-left content, check if the text direction is correctly configured in HTML as left-to-right.

  - When you come accross text written in another language, check if the language is correctly specified in HTML.

    - [RGAA 8.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#8.7)
    - Report problems under the [WCAG SC 3.1.2](https://nldesignsystem.nl/wcag/3.1.2/).

------

## Checklist

## Progress for: Terms and conditions"

Check all steps you have applied, leave all things that were not applicable unchecked.

  - [x] Open the web page and display the Developer Tools side-by-side, so it is convenient to read the content and inspect the HTML code at the same time.
  - [x] Optional: right-click the element with the main content, and click "Expand recursively", to be able to see all HTML elements at a glance.
  - [x] Read the whole page in a logical order, while keeping the content in the browser and the HTML in the developer tools in sync.
  - The main thing to check for semantic HTML elements, is the appropriate use of the following HTML elements:

    - [ ] Check all elements that match this CSS selector: `h1, h2, h3, h4, h5, h6, p, ul, li, ol, dl, dd, dt, table, thead, tbody, tfoot, tr, td, th, caption, figure, img, header, footer, nav, footer`. <!-- TODO: search and form, although they are not part of RGAA -->

    - [ ] When you come accross a `table` that is used as "layout table":
      - [ ] Check it only uses `table`, `tbody`, `tr` and `td` are allowed, and none of the attributes for accessible labels and descriptions.
      - [ ] Check that the table has `role="presentation"`
      - [ ] Check the table's contents in order, cell by cell, row by row. For a `x` by `y` grid it is probably simple to judge. For more complex tables, using `rowspan` or `colspan`, using a screen reader might help you judge the table.

  - [x] After reading a section, consider if the heading of the section was relevant.
  - [x] When you come accross a Heading, check if it is marked up correctly
  - [ ] When you come accross a Quote or a Blockquote, check if it is marked up correctly
  - [x] When you come accross a [Unordered List](https://nldesignsystem.nl/unordered-list/) or [Ordered List](https://nldesignsystem.nl/ordered-list/), check if it is marked up correctly
  - [ ] When you come accross a [Description List](https://nldesignsystem.nl/description-list/), check if it is marked up correctly
  - [x] When you com accross a [Link](https://nldesignsystem.nl/link/) inside surrounding text:
    - [ ] When the link does not have the typical text underline design, [perform RGAA test 10.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#10.6).
    - [ ] When the link looks exactly like the surrounding content, report a "Best practice" to improve the design. This situation passes WCAG SC 1.3.1 and 1.3.2 because no additional information is conveyed by presentation or color, but it is definitely undesirable. <!-- TODO: Refer to best practices for designing a Link in NL Design System -->
  - [ ] When you come accross a Table:
    - [ ] If the table summary relevant, if there is one?
    - [ ] If there is a title for the table, is it associated in HTML and is it relevant?
    - [ ] Are header cells marked up correctly? Basically: is `<th>` used instead of `<td>` for header cells?
    - [ ] Is each data cell associated with the relevant header cells?
    - [ ] Optional, for RGAA: is it a complex table?
      - [ ] Does it have a summary, and the summary have the correct markup?
  - [ ] When you come accross "cryptic content" (ASCII art, emoticon, etc) ...
  - [ ] When you come accross content in right-to-left scripts inside left-to-right content, or the other way around ...
  - [ ] When you come accross text written in another language, check if the language is correctly specified in HTML.
