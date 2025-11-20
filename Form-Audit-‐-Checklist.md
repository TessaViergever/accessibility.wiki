### Forms

When you come accross a form or form controls that are part of the user interface:

- Optional: Check if the form controls of each form are contained in a `<form>` element.

- Check if each form field has a label. <!-- TODO: How to assess this quickly? -->
  - Contributes to [RGAA 11.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.1)
- Check if the visual label has a logical position: <!-- RGAA test 11.4.2 -->
  - Contributes to [RGAA 11.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.4)
  - For checkboxes, radio buttons and switches: the label must come immediately after the form control, either horizontally or vertically.
  - For other form controls: the label must come immediately before the form control, either horizontally or vertically.
  - There must not be so much space between the label and the form control, that the association becomes unclear.
  - When the label is positioned in an illogical position, because of which the label or unstructions are unclear:
    - Report problems under the [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/).
- Check if the label of each form field is relevant.
  - Contributes to [RGAA 11.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.2)
  - Report problems under the [WCAG SC 2.4.6](https://nldesignsystem.nl/wcag/2.4.6/), when the label is not relevant.
- Check if the label of each form field and each button is clear.
  - Contributes to [RGAA 11.9](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.9)
  - Report problems under the [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/).
- Check groups of inputs:
  - Contributes to [RGAA 11.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.5)
  - Contributes to [RGAA 11.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.6)
  - Contributes to [RGAA 11.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.7)
  - When you come accross a Checkbox Group or an Input Group:
    - Check if the fields are grouped correctly with HTML, so they are a group in the accessibility tree. For example: ideally with `<fieldset>`, otherwise with `role="group"`.
  - When you come accross a Radio Group:
    - Check if the fields are grouped correctly with HTML, so they are a group in the accessibility tree. For example: ideally with `<fieldset role="radiogroup">`, otherwise with `role="radiogroup"`, `<fieldset>` or `role="group"`.
  - When you come accross groups of similar form fields that are repeated on the page:
    - This is specifically important when the same type of information is asked, for different purposes, causing the same label to occur multiple times, such as:
      - a delivery address and an invoice address.
      - contact information for multiple persons
    - Check if the fields are grouped correctly with HTML, so they are a group in the accessibility tree.
  - When you come accross issues:
    - Report problems under the [WCAG SC 2.4.2](https://nldesignsystem.nl/wcag/2.4.2/) when the label to the group is not relevant or not clear.
    - Report problems under the [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/) when the label to a form control is unclear, because it is not part of a group.
    - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/) when a group is presented visually, but there is no grouping in the HTML.
- Check if there are any form controls where the visible label isn't equal to the accessible name. For those form controls, check if the visible label is part of the accessible name. <!-- TODO: How to quickly assess when the visible name is different from the accessible name? -->
  - One method is using Polypane: open the website with the Forms Outline panel open. Look back and forth between the developer tools and the website, and check if the visible text in the web page is equal or part of the text in the "Label" column.
  - Contributes to [RGAA 11.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.2)
  - Report problems under the [WCAG SC 2.5.3](https://nldesignsystem.nl/wcag/2.5.3/), when the visible name is not part of the accesible name.
    - Check if the form collects user information, and in that case, follow these additional steps.
      - Check if the information is about any of the following types of data, and the check if has the correct `autocomplete` value.
      - ...
      - Contributes to [RGAA 11.13](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.13)
      - Report problems under the [WCAG SC 1.3.5](https://nldesignsystem.nl/wcag/1.3.5/), when the form control asks for user information without the correct `autocomplete` attribute.
- When you come accross a form field where you are asked provide the same information again, in the same process, check which situation applies:
  - The field is optional. That's okay!
  - The value is auto-populated. That's okay!
  - You can select the previous value. That's okay!
  - The previously entered information is no longer valid. That's okay! <!-- TODO: Add example -->
  - Entering the same information is [essential](https://www.w3.org/TR/WCAG22/#dfn-essential). <!- TODO: Add example -->
  - Otherwise:
    - Report problems under the [WCAG SC 3.3.7](https://nldesignsystem.nl/wcag/3.3.7/)
- When you come accross a Select or Combobox that has groups of options, check that they are available in the accessibility tree:
  - Contributes to [RGAA 11.8](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.8)
  - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), when the group is visible but not correctly specified in HTML.
  - Report problems under the [WCAG SC 2.4.2](https://nldesignsystem.nl/wcag/2.4.2/), when label of any group is not clear or relevant.
- Check if the form can cause legal commitments, cause financial transactions, submits test responses.
  - If that is the case, perform the following checks:
    - Is there an additional step or check before data is deleted or modified?
    - Is there a way to recover the data that is deleted or modified afterwards?
  - Contributes to [RGAA 11.12](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.12)
  - Report problems under the [WCAG SC 3.3.4](https://nldesignsystem.nl/wcag/3.3.4/)
- If possible, attempt to incorrectly fill out the form and submit the form, to see all error messages.
  - Try leaving fields empty, use an incorrect format, use a value that isn't within range, etcetera.
  - By leaving fields empty, find out which fields are mandatory.
  - Check if each error helps to fill out the correct value.
    - An example of a correct value is considered helpful. <!-- RGAA test 11.11.1 -->
    - An description of the correct format for the value is considered helpful. <!-- RGAA test 11.11.2 -->
    - Contributes to [RGAA 11.11](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.11)
    - Report problems under the [WCAG SC 3.3.3](https://nldesignsystem.nl/wcag/3.3.3/)
  - Check if the error and instructions are linked to the form control, typically using `aria-describedby`.
    - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/)
  - Check if the invalid form field has the correct markup: `aria-invalid="true"`.
    - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), when the error is conveyed through visual design and `aria-invalid="true"` is missing. Exception: when the error status is made clear by text, that is associated with the form field, typically with `aria-describedby`.
    - Optional: report a missing `aria-invalid="true"` as best practice.
- Check all mandatory fields:
  - Ideally, the field uses `aria-required="true"` or the `required` attribute.
  - Otherwise, the required state must be described as part of the accessible label or accessible description.
  - Contributes to [RGAA 11.10.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.10.1)
  - Report problems under the [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/) when a mandatory field doesn't have this information.
- Check all fields with error messages:
  - Ideally, the field uses `aria-invalid="true"`.
  - Otherwise, there must be an error message in text that checks all these boxes:
    - [ ] Mentions the name of the form field.
    - [ ] Mentions the field is mandatory, and it hasn't been filled out correctly yet.
  - Check if the error messages are associated with the form control, ideally with `aria-describedby`.
    - Contributes to [RGAA 11.10.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.10.4)
    - Report problems under the [WCAG SC 3.3.3](https://nldesignsystem.nl/wcag/3.3.3/) has an error message that isn't associated with the form control.

----------

## Form: Proposal Form (experiment snel werken Savi + Tessa)
🔗 [Proposal URL](https://accessibility-audit.govocal.com/en/projects/proposals/ideas/new?phase_id=d04ad7e1-26f1-44b6-b7cf-b1a9e0975ba9)

### Forms checklist

**When you come across a form or form controls that are part of the user interface:**

- [x] Optional: Check if the form controls of each form are contained in a `<form>` element.
→ (how to: open DevTools + search <form)
- [x] Check if each form field has a label | [RGAA 11.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.1)
→ (how to: 1st check: use axe insights for web - always check manual as well: open devtools element van input field vinden en daar check of er id is + check for/name)
→ (- check per form step? alles in 1 keer? wat als er veel fields zijn - check je ze allemaal?)
→ (vergelijkbare issue met `for` zoals in #307 )
→(- formulier tot stap 2 getest en potientieel issue gevonden, daarom verder niet de stappen getest)
- [x] Check if the visual label has a logical position | [RGAA 11.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.4)
_📝  Label in an illogical position, label or instructions are unclear? = Report under [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/)._

    * Checkboxes, radio buttons and switches: label must come immediately after the form control, either horizontally or vertically.
    * Other form controls: label must come immediately before the form control, either horizontally or vertically.
    *  Keep labels and their associated form controls visually close to each other (without excessive whitespace)


- [x] Check if the label of each form field is relevant | [RGAA 11.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.2)
  _📝  Label not relevant? = Report under [WCAG SC 2.4.6](https://nldesignsystem.nl/wcag/2.4.6/)_
→ (what is relevant? : heeft label te maken met wat er daarbij gaat gebeuren bijv.)
→ (potentiële finding: uitgebreider bijv. stap 2 description - wel relevant)

- [x] Check if the label of each form field and each button is clear | [RGAA 11.9](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.9)
  _📝  Report problems under the [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/)_
→ (what is clear?: accessible name contains at least visible name)
→ (for example: b van bold = picture maar heeft betekenis maar alleen "b" als accessible name is niet voldoende omdat die niet de visuele context hebben dat het bold is - things have to make sense for every user)

#

**When you come across a Checkbox Group or an Input Group:**

- [x] Check groups of inputs | [RGAA 11.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.5), [RGAA 11.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.6), [RGAA 11.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.7) 

- [x] Check if the fields are grouped correctly with HTML (Accessibility tree shows them in a group, for example: ideally with `<fieldset>`, otherwise with `role="group`".) 
→ (potentially: de group of buttons onder de tags (step 4: details) staan niet in een semantische groep -> checken hoe de SR dit ziet is hiervoor belangrijk. Obv wat daar uit komt wel/geen issue)

#

**When you come across a Radio Group:**

- [x] Check if the fields are grouped correctly with HTML (Accessibility tree shows them in a group, for example: ideally with `<fieldset role="radiogroup">`, otherwise with `role="radiogroup"`, `<fieldset>` or `role="group`". NVT

#

**When you come across groups of similar form fields that are repeated on the page:**
⚠️ _This is specifically important when the same type of information is asked, for different purposes, causing the same label to occur multiple times, such as:_
* a delivery address and an invoice address
* contact information for multiple persons
- [x] Check if the fields are grouped correctly with HTML, so they are a group in the accessibility tree.
  * When the label of the group is not relevant or not clear = report problems under [WCAG SC 2.4.2](https://nldesignsystem.nl/wcag/2.4.2/) 
  * When the label of a form control is unclear, because it is not part of a group = report problems under [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/) 
   * When a group is presented visually, but there is no grouping in the HTML = report problems under [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/) 

- [x] Check if there are any form controls where the visible label isn't equal to the accessible name. For those form controls, check if the visible label is part of the accessible name. | [RGAA 11.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.2)
  _📝  When the visible name is not part of the accessible name = report problems under [WCAG SC 2.5.3](https://nldesignsystem.nl/wcag/2.5.3/)_
→(wat is het verschil met eerdere checklist item met het voorbeeld van bold?)

🔎 One method is using Polypane: 
1. open the website with the Forms Outline panel open. 
2. Look back and forth between the developer tools and the website
3. and check if the visible text in the web page is equal or part of the text in the "Label" column.

- [x] Check if the form collects user information. If yes: follow these additional steps: NVT
  - [x] Check if the information is about any of the following types of data, and the check if has the correct autocomplete value. | [RGAA 11.13](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.13)
  _📝  When the form control asks for user information without the correct autocomplete attribute = report problems under [WCAG SC 1.3.5](https://nldesignsystem.nl/wcag/1.3.5/)_

When you come across a form field where you are asked provide the same information again, in the same process, check which situation applies:
  - The field is optional. That's okay! 
  - The value is auto-populated. That's okay! 
  - You can select the previous value. That's okay! 
  - The previously entered information is no longer valid. That's okay! 
  - Entering the same information is [essential](https://www.w3.org/TR/WCAG22/#dfn-essential). <!- TODO: Add example -->

Otherwise: 📝 Report problems under the [WCAG SC 3.3.7](https://nldesignsystem.nl/wcag/3.3.7/)

#

**When you come across a Select or Combobox that has groups of options:**

- [x] Check that they are available in the accessibility tree | [RGAA 11.8] NVT (https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.8)
  _📝 Group is visible but not correctly specified in HTML = Report problems under [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/)_
  _📝 When label of any group is not clear or relevant = Report problems under [WCAG SC 2.4.2](https://nldesignsystem.nl/wcag/2.4.2/)_

#

**Legal:** 

- [x] Check if the form can cause legal commitments, cause financial transactions, submits test responses. | [RGAA 11.12](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.12). If yes, perform the following checks:
   - [x] Is there an additional step or check before data is deleted or modified?
   - [x] Is there a way to recover the data that is deleted or modified afterwards?
_📝 Report problems under [WCAG SC 3.3.4](https://nldesignsystem.nl/wcag/3.3.4/)_

#

**Error messages:**
→ we zijn tot hier gekomen binnen een uur. We hebben deze checklist doorlopen en ook gelijk notities gemaakt van het proces. We hebben geen nieuwe issues gevonden, wel een aantal die al in kaart waren elders in de sample. Op basis daarvan besloten om die specifieke onderwerpen niet verder te testen (bijv. in de andere stappen van het form) omdat er dus al in kaart was dat er issues elders waren en GoVocal hier dus sowieso al naar moet kijken. Dit zorgt er hopelijk voor dat we sneller maar niet minder secuur werken.

💡 If possible, attempt to incorrectly fill out the form and submit the form, to see all error messages.

- [x] Try leaving fields empty to find out which fields are mandatory, use an incorrect format, use a value that isn't within range, etcetera | [RGAA 11.11](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.11)
 _📝 Report problems under [WCAG SC 3.3.3](https://nldesignsystem.nl/wcag/3.3.3/)_
- [x] Check if each error helps to fill out the correct value.
  * An example of a correct value is considered helpful.
  * An description of the correct format for the value is considered helpful.

- [ ] Check if the error and instructions are linked to the form control (typically using `aria-describedby`).
     _📝  Report problems under [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/)_

- [ ] Check if the invalid form field has the correct markup: `aria-invalid="true"`.
    * 📝  When the error is conveyed through visual design and `aria-invalid="true"` is missing = Report problems under[WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/), 
    * ⚠️ Exception: when the error status is made clear by text, that is associated with the form field (typically with `aria-describedby`).
   * ⭐ Optional: report a missing `aria-invalid="true"` as best practice.

- [ ] Check all mandatory fields | [RGAA 11.10.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.10.1)
   * Ideally, the field uses `aria-required="true"` or the required attribute.
   * Otherwise, the required state must be described as part of the accessible label or accessible description.
   _📝 When a mandatory field doesn't have this information = Report problems under [WCAG SC 3.3.2](https://nldesignsystem.nl/wcag/3.3.2/)_ 

- [x] Check all fields with error messages:
     * Ideally, the field uses `aria-invalid="true"`.
     * Otherwise, there must be an error message in text that checks all these boxes:
           - [ ] Mentions the name of the form field.
           - [ ] Mentions the field is mandatory, and it hasn't been filled out correctly yet.

- [ ] Check if the error messages are associated with the form control (ideally with `aria-describedby`). | [RGAA 11.10.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#11.10.4)
    _📝  Error message that isn't associated with the form control = Report problems under [WCAG SC 3.3.3](https://nldesignsystem.nl/wcag/3.3.3/)_ 