# Flow of Events for *Edit Profile* Use Case 5

## Brief Description

This use case describes all customized behaviors, which are specifically related to the profile editing and viewing functionalities. Members *and* pre-members have full access to the functionality described in this use case.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
* [**Alternative Flows**](#alternative-flows)
* [**Notes**](#notes)  
  
---

## Preconditions

* <a name="5.10"></a>`5.10` <sup>`planned:` [ASSS-177](https://alphasss.atlassian.net/browse/ASSS-177), [ASSS-178](https://alphasss.atlassian.net/browse/ASSS-178)</sup> 
The pre-member or member must have successfully logged in, before this use case can begin. See *[Use Case 4, Log In/Out, Main Flow – 4.3](UC4-Log-In-Out#4.3)*.

## Main Flow

* <a name="5.1"></a>`5.1` <sup>`implemented:` [ASSS-179](https://alphasss.atlassian.net/browse/ASSS-179), [ASSS-180](https://alphasss.atlassian.net/browse/ASSS-180)</sup> 
The use case is started by a pre-member or member (further referred to as a "user") clicking/tapping on the "Profile" selection in the WP top-bar navigation menu. Upon this action, the user shall be always redirected to the "View" tab in the Profile section. See the example mockup below.

* <a name="5.2"></a>`5.2` <sup>`implemented:` [ASSS-181](https://alphasss.atlassian.net/browse/ASSS-181), [ASSS-182](https://alphasss.atlassian.net/browse/ASSS-182)</sup> 
Only the following fields are made viewable to everyone by default.
  * "Nickname." By default, the value is set to the Nickname the user has chosen during the first step of the registration flow. See *[Use Case 2, Register, Main Flow](UC2-Register#main-flow)*.
  * "Display Name." By default, the value is set to be identical to Nickname.
  * "About." By default, the value is empty.
There are no other user profile values. (This is for our first public release. In the future, we will be adding more.) See the example mockup below.

* <a name="5.4"></a>`5.4` <sup>`implemented:` [ASSS-183](https://alphasss.atlassian.net/browse/ASSS-183), [ASSS-184](https://alphasss.atlassian.net/browse/ASSS-184)</sup> 
By default, the profile image shall be a default silhouette (TODO: prepare an image artwork). The image is editable through the default Change Profile Photo UI. Also, the same image, but appropriately resized, must be displayed in the right corner of the WordPress top-bar navigation. See the example mockup below. (Note: this requirement 5.4 is just the default WordPress behavior, so no work is expected. However, I believe the clarification is important.)

* <a name="5.3"></a>`5.3` <sup>`implemented:` [ASSS-185](https://alphasss.atlassian.net/browse/ASSS-185), [ASSS-186](https://alphasss.atlassian.net/browse/ASSS-186)</sup> 
Profile User Interface (UI) shall have tooltips that present useful explanatory information on cursor hover events. The question mark should be a graphic icon (TODO: prepare an image artwork). See the example mockup below. Note: for basic reference on tooltips, please see [Wikipedia article](http://en.wikipedia.org/wiki/Tooltip) and [jQuery docs](http://jqueryui.com/tooltip/).

*TODO: Update images for consistency. Left-side navigation has changed. However, this use case is not affected by the change.* 

<a href="images/UC5-Edit-Profile-View.png" target="_blank"><img src="images/UC5-Edit-Profile-View.png" alt="Use Case 5, Default Profile View Area" height="479" width="640" /></a><br>
**An example mockup of default profile view with a tooltip hover event.** <a href="images/UC5-Edit-Profile-View.png" target="_blank">(Zoom)</a>

* <a name="5.5"></a>`5.5` <sup>`planned:` [ASSS-187](https://alphasss.atlassian.net/browse/ASSS-187), [ASSS-188](https://alphasss.atlassian.net/browse/ASSS-188)</sup> 
When the "Edit" tab is selected, the following information shall be displayed (see also the example mockup below). There should be no additional data entry input elements on the profile edit form, other than these listed below: 
  * Nickname. Shown here for display only, non-editable text label. Note that the nickname is created when the non-member status changes to pre-member; see *[Use Case 2, Register, Main Flow – 2.29](UC2-Register#2.29)*. (Nomenclature note: our term "nickname" is functionally identical to the WP term "username", which is also non-editable; therefore no customization is needed here.)
  * Display Name. Editable. See *[(5.7)](#5.7)* below.
  * About. Editable. See *[(5.8)](#5.8)* below.

* <a name="5.6"></a>`5.6` <sup>`planned:` [ASSS-189](https://alphasss.atlassian.net/browse/ASSS-189), [ASSS-190](https://alphasss.atlassian.net/browse/ASSS-190)</sup> 
On the "Edit" profile area, the following UI elements should be modified from the BuddyPress/ BuddyBoss defaults:
  * Remove the default heading: "Editing 'Required Info' Profile Group
  * Remove the 2 default buttons "Required Info" and "Optional Info".
  * All the profile information should be visually grouped together within the "Edit" area with new headers "Non-Editable Info" and "Optional, Editable Info" (see also the example mockup below).

* <a name="5.7"></a>`5.7` <sup>`planned:` [ASSS-191](https://alphasss.atlassian.net/browse/ASSS-191), [ASSS-193](https://alphasss.atlassian.net/browse/ASSS-193)</sup> 
By default, the "display name" is automatically set by the system to nickname during the first step of the registration, see *[Use Case 2 - Register, Main Flow](UC2-Register#main-flow)*. "display name" cannot be empty. If the user deletes the "display name" from the field, or enters only space character(s), it should be automatically reset to nickname. The current value of the "display name" should be displayed inside the input field in grey color, but once the user clicks inside the field it should change to the regular font color. The user can change her default "display name". See the example mockups below.

* <a name="5.8"></a>`5.8` <sup>`planned:` [ASSS-194](https://alphasss.atlassian.net/browse/ASSS-194), [ASSS-195](https://alphasss.atlassian.net/browse/ASSS-195)</sup> 
The "About" box is initially empty by default. However, when empty or only space character(s), then the display will present a short instructional text inside the box in gray color. Once the user starts typing, the instructional text will disappear. If the "About" value is not empty, then the available text should be displayed in the input box in gray color. Upon clicking inside the text box, the font color should change to normal font color, and the user can continue editing the existing text. The "About" box will accept any safe and secure text string (note, beware of SQL injection or other hacking exploits; always sanitize all user input) up to the maximum of 140 characters in length (the "tweet" size). See also the example mockup below.

* <a name="5.9"></a>`5.9` <sup>`planned:` [ASSS-196](https://alphasss.atlassian.net/browse/ASSS-196), [ASSS-197](https://alphasss.atlassian.net/browse/ASSS-197)</sup> 
The "Edit" profile area shall have the same tooltips as the "View" profile area. See *[(5.3)](#5.3)* above and the example mockup below.

<a href="images/UC5-Edit-Profile-Edit-Area.png" target="_blank"><img src="images/UC5-Edit-Profile-Edit-Area.png" alt="Use Case 5, User Profile Edit Area" height="559" width="640" /></a><br>
**An example mockup of user profile "Edit" tab area.** <a href="images/UC5-Edit-Profile-Edit-Area.png" target="_blank">(Zoom)</a>

* <a name="5.11"></a>`5.11` <sup>`planned:` [ASSS-208](https://alphasss.atlassian.net/browse/ASSS-208), [ASSS-209](https://alphasss.atlassian.net/browse/ASSS-209)</sup> 
The input validation rules for "Display Name" field are identical to the "Nickname" validation rules, see *[Use Case 2 - Register, Alternate Flow E-2. Nickname validation fails](UC2-Register#e-2-nickname-validation-fails)*. The UI styling of the error messages for the "Display Name" input field validation shall be the same as the UI styling for the nickname validation. See the example mockup below.

* <a name="5.12"></a>`5.12` <sup>`planned:` [ASSS-210](https://alphasss.atlassian.net/browse/ASSS-210), [ASSS-211](https://alphasss.atlassian.net/browse/ASSS-211)</sup> 
The "About" field shall accept maximum of 140 characters (tweet-size). Below the input area, a text label will display remaining characters. The number of available characters shall increase or decrease in real-time as the user types inside the text box. There is no need for validation error messages for the "About" field. Once the user reaches the maximum number of characters, then the label shall indicate: "0 characters left" and no more user input will be accepted. See the example mockup below. For some implementation ideas (if needed), see this [stackoverfow discussion](http://stackoverflow.com/questions/2136647/character-countdown-like-on-twitter). (TODO: please talk with me prior to implementing this requirement regarding any backend validation needs and user feedback messaging!).

<a href="images/UC5-Edit-Profile-Area-Validation.png" target="_blank"><img src="images/UC5-Edit-Profile-Area-Validation.png" alt="Use Case 5, User Profile Edit Area Validation" height="479" width="640" /></a><br>
**An example mockup of user profile "Edit" area with validation.** <a href="images/UC5-Edit-Profile-Area-Validation.png" target="_blank">(Zoom)</a>

* <a name="5.13"></a>`5.13` <sup>`implemented:` [ASSS-212](https://alphasss.atlassian.net/browse/ASSS-212), [ASSS-213](https://alphasss.atlassian.net/browse/ASSS-213)</sup> 
"Change Profile Photo" tab area is the BuddyPress/ BuddyBoss the default carryover behavior. Initially, the profile photo is the default silhouette unless changed by the user. (TODO: create the silhouette artwork.)

## Subflows
None.

## Alternative Flows
None.

## Notes

*The following are not requirements – just notes and comments.*

1. For visual consistency and time-to-market expediency, it is *recommended* that GravityForms should be used to implement the "Edit" area form. However, if impractical or time-consuming, it is fine to use some other approach.