# Flow of Events for *Request Invitation* Use Case 12

## Brief Description

The only way to join AlphaSSS is by invitation. This use case provides a mechanism for a pre-member to request an invitation code to join AlphaSSS. See also *[Use Case 1 - Invite Someone](UC1-Invite-Someone)*.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
  * [**S-1. Several "Request Invitation" buttons clicked**](#s-1-several-request-invitation-buttons-clicked)
  * [**S-3. Pre-member clicks to register after code is displayed**](#s-3-pre-member-clicks-to-register-after-code-is-displayed)
  * [**S-4. Request the AlphaSSS team to provide invitation code**](#s-4-request-the-alphasss-team-to-provide-invitation-code)
* [**Alternative Flows**](#alternative-flows)
  * [**E-1. Member, to whom request has been sent, is now offline**](#e-1-member-to-whom-request-has-been-sent-is-now-offline)
* [**System Requirements**](#system-requirements)  
  
---

## Preconditions

* <a name="12.11"></a>`12.11` <sup>`implemented:` [ASSS-65](https://alphasss.atlassian.net/browse/ASSS-65), [ASSS-66](https://alphasss.atlassian.net/browse/ASSS-66)</sup> 
This use case can be started by any user who is *not* currently logged-in, see *[UC4 - Log In/Out](UC4-Log-In-Out)*. The primary purpose of the use case is for the pre-member to request invitation code. Note that there is no rule "one account per one person". Therefore, any member can log out and start *[Use Case 2 - Register](UC2-Register)* to create a new and distinct membership account (provided of course that he/she has a valid invitation code).

## Main Flow

* <a name="12.1"></a>`12.1` <sup>`implemented:` [ASSS-96](https://alphasss.atlassian.net/browse/ASSS-96), [ASSS-97](https://alphasss.atlassian.net/browse/ASSS-97)</sup> 
The use case begins when a pre-member browses the members listing and clicks on the button "Request invitation" *[(S-1)](#s-1-several-request-invitation-buttons-clicked)*, see the mockup below. See also *[Use Case 14 - Browse Listing](UC14-Browse-Listing)*.

* <a name="12.13"></a>`12.13` <sup>`implemented:` [ASSS-98](https://alphasss.atlassian.net/browse/ASSS-98), [ASSS-99](https://alphasss.atlassian.net/browse/ASSS-99)</sup> 
While a a pre-member is browsing the member listings or profiles, the buttons "Request Invitation" should appear next to the nickname/ avatar of all the online members, see the mockup below. See also *[System Requirement - 12.8](#12.8)* below.

<a href="images/UC12-Request-Invitation-Step-1.png" target="_blank"><img src="images/UC12-Request-Invitation-Step-1.png" alt="Use Case 12, Screen 1, request invitation, step 1" height="690" width="640" /></a><br>
**An example mockup of pre-member requesting invitation.** <a href="images/UC12-Request-Invitation-Step-1.png" target="_blank">(Zoom)</a>

* <a name="12.14"></a>`12.14` <sup>`implemented:` [ASSS-100](https://alphasss.atlassian.net/browse/ASSS-100), [ASSS-101](https://alphasss.atlassian.net/browse/ASSS-101)</sup> 
The button "Request Invitation" must *never* appear anywhere on the site for any logged-in member.

* <a name="12.2"></a>`12.2` <sup>`implemented:` [ASSS-102](https://alphasss.atlassian.net/browse/ASSS-102), [ASSS-103](https://alphasss.atlassian.net/browse/ASSS-103)</sup> 
After the pre-member clicks the "Request Invitation" button, the system shall attempt in "real-time" to deliver the message to the the requested member. A confirmation insert is displayed on the same page to show that the invitation request has been sent. See the example mockup, as well as *[(12.10)](#12.10)* and *[(E-1)](#e-1-member-to-whom-request-has-been-sent-is-now-offline)* below.

* <a name="12.18"></a>`12.18` <sup>`implemented:` [ASSS-217](https://alphasss.atlassian.net/browse/ASSS-217), [ASSS-218](https://alphasss.atlassian.net/browse/ASSS-218)</sup> 
As shown in the example mockup below, the confirmation insert message shall contain the nickname of the member to whom the request has been sent.

<a href="images/UC12-Request-Invitation-Confirmation.png" target="_blank"><img src="images/UC12-Request-Invitation-Confirmation.png" alt="Use Case 12, Screen 2, confirmation that request has been sent." height="647" width="640" /></a><br>
**An example mockup of the confirmation that request has been sent.** <a href="images/UC12-Request-Invitation-Confirmation.png" target="_blank">(Zoom)</a>

* <a name="12.3"></a>`12.3` <sup>`implemented:` [ASSS-104](https://alphasss.atlassian.net/browse/ASSS-104), [ASSS-105](https://alphasss.atlassian.net/browse/ASSS-105)</sup> 
After the member clicks on the button to "Deliver the Code", see *[Use Case 1 - Invite Someone, Main Flow - 1.18](UC1-Invite-Someone#1.18)*, the system will display to the pre-member a newly inserted message containing the generated invitation code, the nickname of the member who sent the code and a link/button to complete the registration *[(S-3)](#s-3-pre-member-clicks-to-register-after-code-is-displayed)*, see the example mockup below. The use case ends.

<a href="images/UC12-Request-Invitation-Code-Delivered.png" target="_blank"><img src="images/UC12-Request-Invitation-Code-Delivered.png" alt="Use Case 12, Screen 3, confirmation that request has been sent." height="649" width="640" /></a><br> 
**An example mockup of the newly generated invitation code.** 
<a href="images/UC12-Request-Invitation-Code-Delivered.png" target="_blank">(Zoom)</a>

## Subflows

### S-1. Several "Request Invitation" buttons clicked

* <a name="12.4"></a>`12.4` <sup>`implemented:` [ASSS-106](https://alphasss.atlassian.net/browse/ASSS-106), [ASSS-107](https://alphasss.atlassian.net/browse/ASSS-107)</sup> 
The pre-member can click the "Request Invitation" button for one or more members who are currently online. See also *[(12.1)](#12.1)* above.

* <a name="12.5"></a>`12.5` <sup>`implemented:` [ASSS-108](https://alphasss.atlassian.net/browse/ASSS-108), [ASSS-109](https://alphasss.atlassian.net/browse/ASSS-109)</sup> 
The system shall deliver, in real-time, the invitation code requests to all members whose "Request Invitation" buttons have been clicked. See also *[Use Case 1 - Invite Someone, Main Flow - 1.17](UC1-Invite-Someone#1.17)*.

* <a name="12.6"></a>`12.6` <sup>`implemented:` [ASSS-110](https://alphasss.atlassian.net/browse/ASSS-110), [ASSS-111](https://alphasss.atlassian.net/browse/ASSS-111)</sup> 
When one or more of the members accepts the pre-member's request, only *one* invitation code must be displayed to the pre-member. This must be the code that comes from the member who is the first, i.e. *the fastest* to respond and to click on the button "Deliver the Code". See also *[(12.3)](#12.3)* above. The use case ends.

### S-3. Pre-member clicks to register after code is displayed

* <a name="12.16"></a>`12.16` <sup>`implemented:` [ASSS-122](https://alphasss.atlassian.net/browse/ASSS-122), [ASSS-123](https://alphasss.atlassian.net/browse/ASSS-123)</sup> 
During the existing browser session, the pre-member can click on one of the two links leading to the registration pages: (a) the persistent navigation "Register" button or (b) "register now", click-through link in the confirmation message, see *[(12.3)](#12.3)* and the example mockup above.

* <a name="12.17"></a>`12.17` <sup>`planned:` [ASSS-124](https://alphasss.atlassian.net/browse/ASSS-124), [ASSS-125](https://alphasss.atlassian.net/browse/ASSS-125)</sup> 
If the pre-member executes the "register now" click-through action, then the system shall pass the invitation code to pre-populate the appropriate registration form so that the user does not have to enter the code manually. See also *[Use Case 2 - Register, Main Flow](UC2-Register#main-flow)* or *[Use Case 2 - Register, Subflow S-1. Pre-member submits invitation code at a later time](UC2-Register#s-1-pre-member-submits-invitation-code-at-a-later-time)*. The use case ends.

### S-4. Request the AlphaSSS team to provide invitation code

*NOTE: This subflow solves the problem when there are no members currently online. Therefore, the pre-member cannot request the invitation code from an existing member. This scenario is likely to occur during the early growth phase of AlphaSSS membership.*

* <a name="12.19"></a>`12.19` <sup>`planned:` [ASSS-305](https://alphasss.atlassian.net/browse/ASSS-305), [ASSS-306](https://alphasss.atlassian.net/browse/ASSS-306)</sup> 
The system should keep track of the number of members which are presently online. If the number of online members is less than some calibratable value (for example MIN_NUMBER_OF_MEMBERS_ONLINE_GET_CODE_ALPHASSS) and the pre-member navigates to the final registration step to submit the code, then the text content and the link below the button should dynamically change. See the example mockup below. Also, see *[Use Case 2 - Register, Main Flow - 2.31](UC2-Register#2.31)*.

* <a name="12.20"></a>`12.20` <sup>`planned:` [ASSS-307](https://alphasss.atlassian.net/browse/ASSS-307), [ASSS-308](https://alphasss.atlassian.net/browse/ASSS-308)</sup> 
The calibratable value in *[(12.19)](#12.19)* should be modifiable by the site administrator from the user interface in WP AlphaSSS Invitation plugin settings. The initial default value should be set to 2. (In other words, if there is 1 member online, then the condition is true to display the message.)

<a href="images/UC12-Request-Invitation-Of-AlphaSSS.png" target="_blank"><img src="images/UC12-Request-Invitation-Of-AlphaSSS.png" alt="Use Case 12, if nobody is online, request AlphaSSS to send the invitation code." height="480" width="640" /></a><br> 
**An example mockup for special case to request invitation code from AlphaSSS team.** 
<a href="images/UC12-Request-Invitation-Of-AlphaSSS.png" target="_blank">(Zoom)</a>

* ~~<a name="12.21"></a>`12.21` <sup>`planned:` [ASSS-309](https://alphasss.atlassian.net/browse/ASSS-309), [ASSS-310](https://alphasss.atlassian.net/browse/ASSS-310)</sup> 
The action of clicking on the link "AlphaSSS" should immediately trigger a request to an AlphaSSS "hidden" member.~~

* <a name="12.22"></a>`12.22` <sup>`planned:` [ASSS-311](https://alphasss.atlassian.net/browse/ASSS-311), [ASSS-312](https://alphasss.atlassian.net/browse/ASSS-312)</sup> 
The action of clicking on the link "AlphaSSS" should immediately trigger the system to deliver and display a valid invitation code to the pre-member. The code should be displayed in a dynamically inserted message at the top of the screen. See the example mockup below. Also, see the system requirement *[(12.23)](#12.23)*. The use case ends.

<a href="images/UC12-Request-Invitation-Of-AlphaSSS-Confirmation.png" target="_blank"><img src="images/UC12-Request-Invitation-Of-AlphaSSS-Confirmation.png" alt="Use Case 12. Nobody online. The code has been auto-generated." height="480" width="640" /></a><br> 
**An example mockup showing auto-generated invitation code.** 
<a href="images/UC12-Request-Invitation-Of-AlphaSSS-Confirmation.png" target="_blank">(Zoom)</a>

## Alternative Flows

### E-1. Member, to whom request has been sent, is now offline

* <a name="12.7"></a>`12.7` <sup>`implemented:` [ASSS-112](https://alphasss.atlassian.net/browse/ASSS-112), [ASSS-113](https://alphasss.atlassian.net/browse/ASSS-113)</sup> 
The system may not always be able to respond rapidly – in real-time and with perfect synchronicity – to a member's change of presence (online vs. offline). If the pre-member sends a request for invitation code to the member who has been online just a moment ago, but the actual presence has changed in the meantime to offline, then the invitation code shall not be delivered to the member. See also the *[(12.8)](#12.8)* below.

* <a name="12.9"></a>`12.9` <sup>`implemented:` [ASSS-114](https://alphasss.atlassian.net/browse/ASSS-114), [ASSS-115](https://alphasss.atlassian.net/browse/ASSS-115)</sup> 
Based on the requirement `12.7` directly above, the system will display an error message on the same page so that the pre-member can take further action, see also *[(12.10)](#12.10)* and the example mockup below. The use case continues.

<a href="images/UC12-Request-Invitation-Error-Offline-Member.png" target="_blank"><img src="images/UC12-Request-Invitation-Error-Offline-Member.png" alt="Use Case 12, Screen 4, alert that the member went offline." height="641" width="640" /></a><br> 
**An example mockup of the newly generated invitation code.** 
<a href="images/UC12-Request-Invitation-Error-Offline-Member.png" target="_blank">(Zoom)</a>

## System Requirements

* <a name="12.10"></a>`12.10` <sup>`implemented:` [ASSS-116](https://alphasss.atlassian.net/browse/ASSS-116)</sup> 
All the user feedback display messages, such as alerts or confirmations, should be displayed in-place without redirecting the user to a new page. Use AJAX or jQuery popups or overlays (or any such similar technology).

* <a name="12.15"></a>`12.15` <sup>`implemented:` [ASSS-117](https://alphasss.atlassian.net/browse/ASSS-117)</sup> 
The alerts or confirmation messages, as specified in requirements `12.10` directly above, can be closed by the user by clicking on the [X] button in the top-right corner, as shown in the example mockup sketches above.

* <a name="12.8"></a>`12.8` <sup>`implemented:` [ASSS-118](https://alphasss.atlassian.net/browse/ASSS-118)</sup> 
The system should be capable of detecting the member's presence online vs. offline. Note this requirement is non-trivial. ~~One possibility is to interface via custom API to [iFlyChat](https://iflychat.com/). We need to further investigate and discuss the requirement to determine the implementation strategies: short-term vs. long-term.~~ We have chosen [PubNub]( http://www.pubnub.com/) to implement this functionality.

* <a name="12.23"></a>`12.23` <sup>`planned:` [ASSS-XXX](https://alphasss.atlassian.net/browse/ASSS-XXX), [ASSS-XXX](https://alphasss.atlassian.net/browse/ASSS-XXX)</sup> 
Any invitation codes auto-generated by the AlphaSSS invitation bot must be recorded in the database. Here's a minimum set of information to be stored: the pre-member who requested the code, date-time generated, date-time expired, etc.. (For the purpose of analytics, more data is better than less data -- within reason of course.)