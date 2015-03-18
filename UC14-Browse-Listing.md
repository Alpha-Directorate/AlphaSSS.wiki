# Flow of Events for *Browse Listing* Use Case 14

## Brief Description

This use case is a carryover functionality from BuddyPress/ BuddyBoss. Only the functionalities that need modifications are listed in the requirements below.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
* [**Alternative Flows**](#alternative-flows)  
  
---

## Preconditions

None. Member listing pages are public and visible to all users.

## Main Flow

* <a name="14.1"></a>`14.1` <sup>`implemented:` [ASSS-240](https://alphasss.atlassian.net/browse/ASSS-240), [ASSS-241](https://alphasss.atlassian.net/browse/ASSS-241)</sup> 
This use case can be started by any user navigating to the member listing pages (e.g. by clicking/ tapping on the "Browse" navigation element). In addition to all the default BuddyPress/ BuddyBoss functionalities, an icon Online/ Offline will indicate the member's presence. The icon (TODO: Need to someone to create the icon artwork) will be shown to the right side of the member profile and below the activity time text label. See the example mockup below.

* <a name="14.2"></a>`14.2` <sup>`implemented:` [ASSS-268](https://alphasss.atlassian.net/browse/ASSS-268), [ASSS-269](https://alphasss.atlassian.net/browse/ASSS-269)</sup> 
The member listing pages shall show only members: those who are currently *online* as well as those who are *offline*. The listing pages shall never show pre-members. See the example mockup below.

<a href="images/UC14-Browse-Listing-1.png" target="_blank"><img src="images/UC14-Browse-Listing-1.png" alt="Use Case 14, Browse Listing with the Presence Indicator icon." height="437" width="640" /></a><br> 
**An example mockup of the member listing with the presence indicator icon.** 
<a href="images/UC14-Browse-Listing-1.png" target="_blank">(Zoom)</a>

## Subflows

None.

## Alternative Flows

None.
