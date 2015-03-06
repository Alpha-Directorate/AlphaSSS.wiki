# Flow of Events for *Teams* Use Case 17

## Brief Description

This use case is a simplified carryover functionality of BuddyPress. The term "Groups" should be globally replaced by "Teams". A few screens of "Team Creation" flow have been removed (considered as unnecessary).
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
* [**Alternative Flows**](#alternative-flows)

---

## Preconditions

There are no preconditions to browse XXX *[Main Flow](main-flow)*. However, in order to execute the XXX *[(S-1. Create a Team)](create-a-team)*, the user must be a member.

## Main Flow

None. The viewing or browsing through Teams' listings and discussions are wide open to the public. There are no hidden, and no private Teams.

## Subflows

### S-1. Create a Team

* <a name="17.1"></a>`17.1` This subflow can be started by any member, and it cannot be started by pre-member. The subflow begins when the member navigates to the top-bar "Team" choice, and then chooses the "Create a Team" selection. See the example mockup below.

<a href="images/UC17-Teams-Navigate.png" target="_blank"><img src="images/UC17-Teams-Navigate.png" alt="Use Case 17, Default Entry Point into Teams Menu." height="375" width="640" /></a><br> 
**An example mockup illustrating default "Teams" navigation first-level menu.** 
<a href="images/UC17-Teams-Navigate.png" target="_blank">(Zoom)</a>

* <a name="17.2"></a>`17.2` After the member chooses the "Create a Team" selection, then the system displays to the member the first step of the Team creation flow, where she can enter the required "Team Name" and the required "Team Description." See the example mockup below.

* <a name="17.3"></a>`17.3` On the first screen of the "Create a Team" flow, the member must submit 2 required fields:
  * "Team Name"
  * "Team Description"  
  See the example mockup below.

* <a name="17.4"></a>`17.4` The validation logic of the "Team Name" and "Team Description" fields is carryover from BuddyPress with the exception of the "Team Description" maximum number of characters, which is limited to the maximum of 140. As the member types inside the box, a text label with the remaining number of characters will be updated dynamically below the "Team Description" input box, see the *[Use Case 5 – Edit-Profile, Main Flow – 5.12](UC5-Edit-Profile#5.12)*. The approximate location of the character countdown label should as in the example mockup below.

* <a name="17.5"></a>`17.5` There will be 3 tooltips that should expand upon the mouse hover events. The strategy and software implementation of the tooltips should be the same as described in the *[Use Case 5 – Edit-Profile, Main Flow – 5.3](UC5-Edit-Profile#5.3)*. See the example mockup below for the tooltips' approximate locations next to the labels "Teams", "Team Name (required)" and "Team Description (required)".

<a href="images/UC17-Teams-Create-Step-1.png" target="_blank"><img src="images/UC17-Teams-Create-Step-1.png" alt="Use Case 17, Create New Team, Step 1." height="375" width="640" /></a><br> 
**An example mockup illustrating the first step in the new team creation flow.** 
<a href="images/UC17-Teams-Create-Step-1.png" target="_blank">(Zoom)</a>

## Alternative Flows

None.
