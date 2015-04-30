# Flow of Events for *Teams* Use Case 17
<br>
<br>
_Note this document is no longer maintained here. See the [AlphaSSS Confluence wiki](https://alphasss.atlassian.net/wiki/display/REQ/Use+Case+17+-+Create+Group) for any further documentation updates._
<br>
<br>
## Brief Description

This use case is a simplified carryover functionality of BuddyPress. The term "Groups" should be globally replaced by "Teams". A few screens of "Team Creation" flow have been removed (considered as unnecessary).
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
  * [**S-1. Create a Team**](#s-1-create-a-team)
* [**Alternative Flows**](#alternative-flows)

---

## Preconditions

There are no preconditions for the *[Main Flow](#main-flow)*. However, in order to execute the subflow *[(S-1)](#create-a-team)*, the user must be a member.

## Main Flow

None. The viewing or browsing through all Teams' listings and discussions are publicly open and visible to anyone. There are no hidden, and no private Teams.

## Subflows

### S-1. Create a Team

* <a name="17.1"></a>`17.1` <sup>`planned:` [ASSS-271](https://alphasss.atlassian.net/browse/ASSS-271), [ASSS-272](https://alphasss.atlassian.net/browse/ASSS-272)</sup> 
This subflow can be started by any member, but it cannot be started by pre-member. The subflow begins when the member navigates to the top-bar "Team" choice, and then chooses the "Create a Team" sub-selection. See the example mockup below.

<a href="images/UC17-Teams-Navigate.png" target="_blank"><img src="images/UC17-Teams-Navigate.png" alt="Use Case 17, Default Entry Point into Teams Menu." height="375" width="640" /></a><br> 
**An example mockup illustrating default "Teams" navigation first-level menu.** 
<a href="images/UC17-Teams-Navigate.png" target="_blank">(Zoom)</a>

* <a name="17.2"></a>`17.2` <sup>`planned:` [ASSS-273](https://alphasss.atlassian.net/browse/ASSS-273), [ASSS-274](https://alphasss.atlassian.net/browse/ASSS-274)</sup> 
After the member chooses the "Create a Team" sub-selection, then the system displays to the member the first step of the Team creation flow, where she can enter the required "Team Name" and the required "Team Description." See the example mockup below.

* <a name="17.3"></a>`17.3` <sup>`planned:` [ASSS-275](https://alphasss.atlassian.net/browse/ASSS-275), [ASSS-276](https://alphasss.atlassian.net/browse/ASSS-276)</sup> 
On the first screen of the "Create a Team" flow, the member must submit 2 required fields:
  * "Team Name"
  * "Team Description"  
  See the example mockup below.

* <a name="17.4"></a>`17.4` <sup>`planned:` [ASSS-277](https://alphasss.atlassian.net/browse/ASSS-277), [ASSS-278](https://alphasss.atlassian.net/browse/ASSS-278)</sup> 
The validation logic of the "Team Name" and "Team Description" fields is carryover from BuddyPress with the exception of the "Team Description" maximum number of characters, which is limited to 140. As the member types inside the box, a text label with the remaining number of characters will be updated dynamically below the "Team Description" input box, see the *[Use Case 5 – Edit-Profile, Main Flow – 5.12](UC5-Edit-Profile#5.12)*. The approximate location of the character countdown label should as in the example mockup below.

* <a name="17.5"></a>`17.5` <sup>`planned:` [ASSS-279](https://alphasss.atlassian.net/browse/ASSS-279), [ASSS-280](https://alphasss.atlassian.net/browse/ASSS-280)</sup> 
On the "Details" screen, there should be 3 tooltips that should expand upon the mouse hover events. The strategy and software implementation of the tooltips should be the same as described in the *[Use Case 5 – Edit-Profile, Main Flow – 5.3](UC5-Edit-Profile#5.3)*. See the example mockup below for the tooltips' approximate locations next to the labels "Teams", "Team Name (required)" and "Team Description (required)".

<a href="images/UC17-Teams-Create-Step-1.png" target="_blank"><img src="images/UC17-Teams-Create-Step-1.png" alt="Use Case 17, Create New Team, Step 1: Details" height="375" width="640" /></a><br> 
**An example mockup illustrating the first step in the new team creation flow.** 
<a href="images/UC17-Teams-Create-Step-1.png" target="_blank">(Zoom)</a>

* <a name="17.6"></a>`17.6` <sup>`planned:` [ASSS-281](https://alphasss.atlassian.net/browse/ASSS-281), [ASSS-282](https://alphasss.atlassian.net/browse/ASSS-282)</sup> 
*All* teams should have the following three default properties assigned automatically: (1) They should be public and visible to anyone. (2) Any team member should be able to send invitations to join the team. (3) They should all have associated discussion forums. Therefore, the following default BuddyPress screens should *not* be available in the AlphaSSS Team creation flow: "Settings" and "Forum".

* <a name="17.7"></a>`17.7` <sup>`planned:` [ASSS-283](https://alphasss.atlassian.net/browse/ASSS-283), [ASSS-284](https://alphasss.atlassian.net/browse/ASSS-284)</sup> 
Upon clicking on the button in the first step , the  "Details" screen, the system should next display the "Photo" upload screen. This screen should have the default BuddyPress layout and functionalities without any changes. See the example mockup below.

<a href="images/UC17-Teams-Create-Step-2.png" target="_blank"><img src="images/UC17-Teams-Create-Step-2.png" alt="Use Case 17, Create New Team, Step 2: Photo" height="480" width="640" /></a><br> 
**An example mockup illustrating the second step in the new team creation flow.** 
<a href="images/UC17-Teams-Create-Step-2.png" target="_blank">(Zoom)</a>

* <a name="17.8"></a>`17.8` <sup>`planned:` [ASSS-285](https://alphasss.atlassian.net/browse/ASSS-285), [ASSS-286](https://alphasss.atlassian.net/browse/ASSS-286)</sup> 
Upon clicking on the button in the second step , the  "Photo" screen, the system should next display the "Invites" screen. This screen should have the default BuddyPress layout and functionalities without any changes. See the example mockup below.

* <a name="17.9"></a>`17.9` <sup>`planned:` [ASSS-300](https://alphasss.atlassian.net/browse/ASSS-300), [ASSS-301](https://alphasss.atlassian.net/browse/ASSS-301)</sup> 
The nicknames list of contacts in *[(17.8)](#17.8)* above should be ordered alphabetically, and the alphabetic ordering should be case-insensitive. *(I assume that this is a default BuddyBoss functionality, but if it is not, and significant custom coding would be required, then please let me know so that we can decide what to do.)*

<a href="images/UC17-Teams-Create-Step-3.png" target="_blank"><img src="images/UC17-Teams-Create-Step-3.png" alt="Use Case 17, Create New Team, Step 3: Invites" height="375" width="640" /></a><br> 
**An example mockup illustrating the 3rd and final step in the new team creation flow.** 
<a href="images/UC17-Teams-Create-Step-3.png" target="_blank">(Zoom)</a>

## Alternative Flows

None.
