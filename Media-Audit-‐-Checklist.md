# Media audit

## 5.3 Video and Media Accessibility

### 5.3.1 Pre-recorded Time-based Media Testing

🗣️ _**Definition**: Time-based media refers to audio or video content that plays over time, including audio recordings, video files, multimedia presentations, and synchronized audio-video content. This includes both streamed and downloadable media files._

**Transcripts and Audio Descriptions:**

🗣️ _**Definition**: Text transcription is a complete text version of all spoken content, sound effects, and relevant audio information._
<br/>
🗣️ _**Definition**: Audio description is a narrated description of visual elements, actions, and scene changes that are important to understanding the content but not conveyed through dialogue or other audio._

- [ ]  Does each pre-recorded time-based media have, if necessary, a text transcription or audio description (except in special cases)? | [RGAA Test 4.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.1)<br/>
  _📝 Audio-only content = report errors under [WCAG SC 1.2.1](https://nldesignsystem.nl/wcag/1.2.1/)_ <br/>
  _📝 Video content = report errors under [WCAG SC 1.2.3](https://nldesignsystem.nl/wcag/1.2.3/)_ 

- [ ] For each pre-recorded time-based media with a text transcription or synchronized audio description, are these relevant (except in special cases)? | [RGAA Test 4.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.2)<br/>
_📝 Audio-only content = report errors under [WCAG SC 1.2.1](https://nldesignsystem.nl/wcag/1.2.1/)_ <br/>
_📝 Video content = report errors under [WCAG SC 1.2.3](https://nldesignsystem.nl/wcag/1.2.3/)_

**Synchronized Captions:**

- [ ] Does each pre-recorded synchronized time-based media have, if necessary, synchronized captions/subtitles (except in special cases)? | [RGAA Test 4.3](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.3) <br/>
_📝 Report errors under [WCAG SC 1.2.2](https://nldesignsystem.nl/wcag/1.2.2/)_

🗣️ _**Definition**: Synchronized captions/subtitles is text overlay that displays spoken dialogue, sound effects, and other audio information at the same time as the corresponding audio occurs_ <br/>
🗣️ _**Definition**: Synchronized time-based media is video content that includes both visual and audio components that play together_

  ⚠️ Important terminology note: While this guide uses both terms, there are distinctions:<br/>
 🗣️ _**Definition**: Captions are designed for deaf and hard-of-hearing viewers; include all audio information (dialogue, sound effects, music, speaker identification); assume viewers cannot hear audio at all_<br/>
    _- Example: "[Phone ringing]", "[Suspenseful music]", "JOHN: Where are you going?"_ <br/>
🗣️ _**Definition**: Subtitles are primarily for viewers who can hear but need text support (language translation, noisy environments); typically focus on spoken dialogue only_ <br/>
    _- Example: "Where are you going?" (without sound effect descriptions)_

  **For accessibility compliance:** Both RGAA (uses "subtitles") and WCAG (uses "captions") require the same complete audio information that includes sound effects and speaker identification, regardless of terminology used.

**Caption Quality Assessment:**

- [ ] For each pre-recorded synchronized time-based media with synchronized captions, does at least one caption track meet these conditions? | [RGAA Test 4.4](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.4)
  - The captions are in the language of the video
  - The captions are relevant (accurately represent the audio content)
  - The captions are correctly synchronized (appear at the right time with the corresponding audio)
 _📝  Captions fail these quality requirements = report errors under [WCAG SC 1.2.2](https://nldesignsystem.nl/wcag/1.2.2/)_

**Audio Description for Pre-recorded Video:**

- [ ] Does each pre-recorded synchronized time-based media have, if necessary, an audio description track (except in special cases)? | [RGAA Test 4.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.5)
_📝 Report errors under [WCAG SC 1.2.5](https://nldesignsystem.nl/wcag/1.2.5/)_

**Special Cases for Pre-recorded Media (RGAA 4.1, 4.2, 4.3, 4.5):**
The following content is exempt from transcript, caption, and audio description requirements:

- Time-based media used for decorative purposes (provides no information)
- Time-based media that is itself an alternative to page content (e.g., sign language videos, text vocalization)
- Time-based media used to access a larger version
- Time-based media used as a CAPTCHA
- Time-based media that is part of a test that would become useless if alternatives were provided
- Time-based media published before 23 September 2020 (per Luxembourg law of 28 May 2019)

#### 5.3.3 Media Player Controls and Interface

**Definition:** Media player controls refer to the interactive elements that allow users to operate audio or video content, including play/pause buttons, volume controls, seek bars, caption toggles, and fullscreen options.

**Audio Description Quality Assessment:**

- [ ] For each pre-recorded time-based media with a synchronized audio description, is this audio description relevant? | [RGAA Test 4.6](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.6)
_📝 Report errors under [WCAG SC 1.2.5](https://nldesignsystem.nl/wcag/1.2.5/)_

**Media Player Accessibility:**

- [ ] For time-based media players, ensure compatibility with assistive technologies

  - **Note:** Media player compatibility is covered by general WCAG requirements but does not have a specific RGAA test methodology


**Media Identification:**

- [ ] Is each time-based media clearly identifiable (excluding special cases)? | [RGAA Test 4.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.7)
_📝 Report errors under [WCAG SC 1.1.1](https://nldesignsystem.nl/wcag/1.1.1/)_

**Special Case for Media Identification (RGAA 4.7):**
⚠️ _This criterion does not apply when time-based media is used for decorative purposes (provides no information)._

**Media Player Keyboard Accessibility:**

- [ ] Does each time-based media have a media player that is keyboard accessible and controllable? | [RGAA Test 4.11](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.11)
  - [x] Ensure all player controls (play/pause, volume, seek, captions toggle, fullscreen) can be operated with keyboard only
 _📝 Report errors under [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/)_

**Media Control Labeling:**

- [ ] For each time-based media player, are the necessary media controls accessible and correctly labeled?

  - This contributes to [RGAA Test 4.11](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.11) (for operability) and general WCAG requirements (for labeling)
📝  Report errors under [WCAG SC 4.1.2](https://nldesignsystem.nl/wcag/4.1.2/) and/or [WCAG SC 1.1.1](https://nldesignsystem.nl/wcag/1.1.1/)

#### 5.3.5 Advanced Media Features

**Media Player Control Accessibility:**

- [ ] Is the viewing of each time-based media, if required, accessible and operable by keyboard and any pointing device? | [RGAA Test 4.11](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.11)
_📝 Report errors under [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/), [WCAG SC 2.1.2](https://nldesignsystem.nl/wcag/2.1.2/) and/or [WCAG SC 2.5.1](https://nldesignsystem.nl/wcag/2.5.1/)_

**Non-time-based Media Control Accessibility:**

- [ ] Is the viewing of each non-time-based media accessible and operable by keyboard and any pointing device? |  [RGAA Test 4.12](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.12)
_📝 Report errors under [WCAG SC 2.1.1](https://nldesignsystem.nl/wcag/2.1.1/) and/or [WCAG SC 2.1.2](https://nldesignsystem.nl/wcag/2.1.2/)_

**Media Assistive Technology Compatibility:**

- [ ] s each time-based media and non-time-based media compatible with assistive technologies (excluding special cases)? | [RGAA Test 4.13](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#4.13)
_📝 Report errors under [WCAG SC 4.1.2](https://nldesignsystem.nl/wcag/4.1.2/)_

**Special Case for Media Assistive Technology Compatibility (RGAA 4.13):**
_⚠️ This criterion does not apply when time-based media or non-time-based media is used for decorative purposes (provides no information)._

**Media Content Information (Non-RGAA):**

- [ ] For each synchronized time-based media, is textual information about the media content available (title, audio description, subtitles, etc.)?

  - **Note:** Media content information requirements are covered by general WCAG requirements but do not have a specific RGAA test methodology
_📝 Report errors under [WCAG SC 1.1.1](https://nldesignsystem.nl/wcag/1.1.1/)_

#### 5.3.6 RAWeb Extended Requirements (Luxembourg-specific)

**Caption and Audio Description Control Features:**

- [ ] For each time-based media that has a captions or audio description track, do the control features for these alternatives meet these conditions? | [RAWeb Test 4.14](https://accessibilite.public.lu/en/raweb1/criteres.html#crit-4-14)
  - The feature that enables captions to be activated and deactivated is presented at the same level as the main features
  - The feature that enables and disables audio description is presented at the same level as the main features

**Media Processing and Conversion:**

- [ ] For each feature that transmits, converts or records pre-recorded synchronised time-based media that has a captions track, do the captions meet at the end of the process these conditions? | [RAWeb Test 4.15](https://accessibilite.public.lu/en/raweb1/criteres.html#crit-4-15)

- [ ] For each feature that transmits, converts or records pre-recorded time-based media with audio description, at the end of the process does the audio description meet these conditions? | [RAWeb Test 4.16](https://accessibilite.public.lu/en/raweb1/criteres.html#crit-4-16)

**Caption Presentation and Customization:**

- [ ] For each pre-recorded time-based media, does the presentation of the captions respect one of these conditions? | [RAWeb Test 4.17](https://accessibilite.public.lu/en/raweb1/criteres.html#crit-4-17)
  - The user-defined caption presentation system settings apply to the captions → 👀 hoe test ik dit?
  - There is a feature on the page that allows the user to change the caption presentation settings → 👀 hoe test ik dit?

**Special Case for Caption Presentation (RAWeb 4.17):**
This criterion does not apply to **open captions:** Captions that are permanently embedded directly into the video image and cannot be turned on or off by the user (as opposed to closed captions which can be toggled).

**Caption Vocalization:**

- [ ] Does every pre-recorded synchronised time-based media with subtitles meet one of these conditions (excluding special cases)? |  [RAWeb Test 4.18](https://accessibilite.public.lu/en/raweb1/criteres.html#crit-4-18)
  - A sound track containing a vocalisation of all the subtitles can be activated by the user
  - An available feature that allows subtitles to be vocalised
  - The subtitles can be vocalised by assistive technologies
  - An alternative version is available, with all the subtitles vocalised, accessible via an adjacent link or button

**Special Case for Caption Vocalization (RAWeb 4.18):**
_⚠️ This criterion does not apply to subtitles embedded in the video (open captions)._

#### 5.3.7 Color and Visual Information in Media

**Color-only Information in Media:**

- [ ] Check that information is not conveyed by color alone in video content | [RGAA Test 3.1.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#3.1.5)
_📝 Report errors under [WCAG SC 1.4.1](https://nldesignsystem.nl/wcag/1.4.1/)_

#### 5.3.8 Charts, Maps, and Complex Visual Content

**Charts/Maps:** | [RGAA Test 3.1.5](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#3.1.5)

- [ ]  Text equivalents (table fallback or summary) are provided
- [ ] There is keyboard panning/zooming or a "list view" alternative provided
- [ ] Information is not conveyed by color alone

_📝 Report errors under [WCAG SC 1.4.1](https://nldesignsystem.nl/wcag/1.4.1/)_

→  Deze page: https://accessibility-audit.govocal.com/en/projects/mapping-building-protected-bike-lanes
heeft best wel wat grafieken. maar bij media audit staat deze pagina niet als todo.

#### 5.3.9 Third-party Embeds and External Media

**Third-party Embeds:**

- [ ] Test embedded content (chat widgets, ads, social media) for accessibility
- [ ] If unfixable, provide alternative paths to the same functionality or information

