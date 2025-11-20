## DoD: de checklist is op iedere pagina gedaan

- [ ] Tab + SR | top to bottom (Safari + Voice Over)
- [ ] Tab + SR | bottom to top  (Safari + Voice Over)
- [ ] mobile (bijv. android talkback of IOS voiceover apple - must voor RGAA) - snelle check: geen code onderzoeken (small viewport is al gecheckt)

----

### 4.5 Screenreader Testing 
(deze info komt uit het huidge toegankelijkheidsdocument en is mogelijk nog niet volledig)

**Prioritize at least two combinations:**

- **Windows + NVDA (free)**
- **macOS + VoiceOver + Safari**
- Optionally **JAWS**, **iOS VoiceOver**, **Android TalkBack** for mobile flows

**Testing walkthrough:**

1. **Page overview**: open **headings list** and **landmarks list** (NVDA: `NVDA+F7`, Screenreader: `VO + U (open the Rotor) and select "Headings" and/or "Landmarks"`). Are they descriptive and hierarchical?
2. **Page title:** Verify it's read on load and it is **unique per page**.

- TODO: Is there a more efficient way to check this? For example: check the `<title>` for every web page in the sample. Or check the "History" browser menu, so it is convienent to check the web page states added using the [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API)?
- Report errors under [WCAG SC 2.4.2](https://nldesignsystem.nl/wcag/2.4.2/)

3. **Landmarks**: there's exactly one main, and meaningful navigation/banner/footer/complementary/regions.
4. **Images**: Check informative images have concise alternative text and decorative images are hidden (`alt="" or role="presentation"`).
5. **Links & buttons**: Verify each link's purpose is clear **out of context** ("Read more" should be "Read more about {topic}"). Confirm buttons are identified as buttons, not links.
6. **Reading order:** Navigate linearly through content to verify it matches visual order of the page.
7. Test with both beginner and advanced screen reader verbosity settings to ensure content works for users of different experience levels.
8. Don't only note binary failures (e.g. “alt text missing” Yes/No), include problems with the quality of the accessible experience (document issues that make content difficult to understand or navigate).

**Examples of quality-related issues to log:**

- Alt text that restates filenames or is too verbose
- Non-descriptive control names (e.g., "button 123")
- Over-announcing from redundant ARIA
- State quality not shared (e.g., "checkbox" is read without announcing whether's it's checked or not)

### 4.6 Additional test

- Optional, for BITV 2.0 in Germany:
  check if the homepage contains an explaination in:

  - [ ] [Easy Language](https://bik-fuer-alle.de/leichte-sprache-und-gebaerdensprache.html)
  - [ ] German Sign Language

  - Contributes to [BIK-BITV test method](https://bitvtest.de/test-methodik/web/beschreibung-des-pruefverfahrens)
  - The specific information that must be given in Easy Language and German Sign Language is described in [Section 4](https://www.gesetze-im-internet.de/bitv_2_0/__4.html), but it does not need to be tested

  - [ ] Check if there is an accessibility statement, which is required for BITV 2.0 in Germany.

### Test device motion

- Find instances of device motion:
  - Device motion events are very rare on the web, and this check is not relevant for most pages.
  - Ask the client for instances where device motion is used, and use the list of instances shared by the client.
    - Report errors under [WCAG SC 2.5.4](https://nldesignsystem.nl/wcag/2.5.4/)
    - Most likely you will report WCAG SC 2.5.4 as "Not present"
  - If you want to very specificly explore the site, to find instances where device motion is used, you can use the following technique. Run the following script in the Chrome Developer Tools on each page to detect event listeners for device motion events:

```js
// Script is inspired by: https://stackoverflow.com/a/45842339
[
  [window, ["devicemotion", "deviceorientation", "deviceorientationabsolute", "orientationchange"]],
  [screen.orientation, ["change"]],
].reduce(function (pre, [evtTarget, relevantEvtTypes]) {
  var evtObj = getEventListeners(evtTarget);
  Object.keys(evtObj).forEach(function (evtType) {
    if (!relevantEvtTypes.includes(evtType)) return;
    if (!Array.isArray(pre[evtType])) {
      pre[evtType] = [];
    }
    pre[evtType].push(evtObj);
  });
  return pre;
}, {});
```

- When the returned object is empty, there are event handlers that respond to device motion, and this WCAG SC has no relevant content.

  - [Perform RGAA Test 13.12.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.12.1): test if all actions can be performed without device motion, or if they fall under an exception
  - [Perform RGAA Test 13.12.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.12.3): test if the page can be configured to ignore device motion, and that the configuration works.

- Find instances of device gestures.

  - Device gestures are very rare on the web. This is something native applications more frequently implement, such as [&#34;Shake to undo&#34; on iOS](https://support.apple.com/en-gb/guide/iphone/iph77bcdd132/ios)
  - [Perform RGAA Test 13.12.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.12.2): test if all actions can be performed without the gesture, or if they fall under an exception.

#### Looking back

- Check your notes or try to remember if there was any flashing content
  - [Perform RGAA Test 13.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.7)
  - Report problems under the [WCAG SC 2.3.1](https://nldesignsystem.nl/wcag/2.3.1/) when the flashes exceed the threshold.
- Check your notes or try to remember if there were any pages with a redirect.
  - [Perform RGAA Test 13.1.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.1.1)
  - Report problems under the [WCAG SC 1.3.1](https://nldesignsystem.nl/wcag/1.3.1/)
- Check your notes or try to remember if any windows were opened automatically
  - [Perform RGAA Test 13.2.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.2.1): test if all actions https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.2.1
- Check your notes or try to remember if there was any automatically moving, blinking or scrolling content.
  - [Perform RGAA Test 13.8](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.8)
  - Report problems under the [WCAG SC 2.2.2](https://nldesignsystem.nl/wcag/2.2.2/) for moving, blinking or scrolling content.

<details>
<summary><h4>NVDA Screen Reader Setup and Basic Commands</h4></summary>

<b>Getting Started with NVDA:</b>

- Download and install NVDA from nvaccess.org (free)
- Launch NVDA (it will start speaking immediately)
- To temporarily stop speech: press `Control` key
- To exit NVDA: `NVDA + Q` (NVDA key is typically `Insert` or `CapsLock`)

<b>Essential NVDA Commands for Testing:</b>

- <b>NVDA key</b>: `Insert` (desktop) or `CapsLock` (laptop layout)
- **Start/stop reading**: `NVDA + Down Arrow` (say all from cursor)
- **Navigate by element**:
  - Headings: `H` (next) / `Shift + H` (previous)
  - Links: `K` / `Shift + K`
  - Buttons: `B` / `Shift + B`
  - Form fields: `F` / `Shift + F`
  - Tables: `T` / `Shift + T`
  - Landmarks: `D` / `Shift + D`
- **Elements list**: `NVDA + F7` (browse headings, links, landmarks)
- **Read current line**: `NVDA + Up Arrow`
- **Read character**: `NVDA + Period`
- **Read word**: `NVDA + Numpad 5`
- **Where am I**: `NVDA + Numpad 5` (twice quickly)

<b>Testing Forms with NVDA:</b>

- Navigate to form: Use `F` / `Shift + F`
- Listen for: Label, field type, required status, current value
- Check for: `aria-describedby` content (additional help text)
- Test error states: Ensure errors are announced when focus moves to field
</details>
<details>
<summary><h4>macOS VoiceOver Setup and Basic Commands</h4></summary>
<b>Getting Started with VoiceOver:</b>

- Enable: `Command + F5` or System Preferences > Accessibility > VoiceOver
- **Optional**:VoiceOver will start with a tutorial - complete it for basic familiarity
- **VO keys**: `Control + Option` (held together)

**Essential VoiceOver Commands for Testing:**

- **Start/stop reading**: `VO + A` (read all from current position)
- **VoiceOver cursor navigation**: `VO + Arrow keys`
- **Interact with web content**: `VO + Shift + Down Arrow` (enter web area)
- **Stop interacting**: `VO + Shift + Up Arrow`
- **Rotor navigation**: `VO + U` (then use arrow keys to select category)
  - Use rotor to navigate headings, links, form controls, landmarks
- **Navigate by element**:
  - Headings: `VO + Command + H`
  - Links: `VO + Command + L`
  - Form controls: `VO + Command + J`
  - Tables: `VO + Command + T`
- **Read current item**: `VO + F3`
- **Where am I**: `VO + F4`
- **Pause/resume speech**: `Control`
</details>
<details>
<summary><h4>Testing Specific Components:</h4></summary>

**Tables:**

- Navigate to table with `T` (NVDA) or use rotor (VoiceOver)
- Listen for: Table summary, row/column headers
- Navigate cells: `Control + Alt + Arrow keys` (NVDA) or `VO + Arrow keys` (VoiceOver)
- Verify headers are announced with each cell

**Forms:**

- Check labels are read with field type
- Test required field announcements
- Verify error messages and instructions are announced
- Test fieldset/legend announcements for grouped controls

**Interactive Elements:**

- Buttons: Should announce as "button" and include accessible name
- Links: Should include purpose/destination, distinguish from buttons
- Dropdowns: Should announce options and current selection
- Checkboxes/Radios: Should announce current state (checked/unchecked)

**Dynamic Content:**

- Test ARIA live regions: Make changes that should trigger announcements
- Loading states: Verify "busy" or loading status is communicated
- Modal dialogs: Ensure focus moves to dialog and background is inert
</details>