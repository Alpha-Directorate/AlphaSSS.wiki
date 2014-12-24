# Flow of Events for *Request Invitation* Use Case 12

## Brief Description

The use case is typically started by a non-member (it may also be started by logged-out member.) It allows him/her to request an invitation code to register as a new member. See also: *[Use Case 2 - Register](UC2-Register)*.

## Preconditions

* <a name="12.11"></a>`12.11` This use case can be started by any user who is *not* currently logged-in. In fact, since we do not have a rule *"one account per one person"*, any existing member can log out and go start *[UC2 - Register]()* use case to create a new, separate membership account. See also: *[UC4 - Log In/Out]()* (TODO link).

## Main Flow

* <a name="12.13"></a>`12.13` While any non-member, or a logged-out member, is browsing the members' listings or profiles, the button "Request Invitation" should appear somewhere next to the online member's nickname/ avatar. The button must never appear while a logged-in member is browsing the site. See also, *[System Requirement 12.8](#12.8)*.

* <a name="TODO.16"></a>`TODO.16` (TODO - wrong number.) Any non-member, who is currently browsing the member listings or profiles, can press the "Request Invitation" button (TODO list to req. in UC12). When this event happens, the system shall attempt, in real-time, to deliver the message to the browser window of the requested member regardless of the page the member is currently displaying, see the mockup below (e.g. via AJAX technology.) 
* <a name="12.1"></a>`12.1` The use case begins when a non-member navigates to the "Browse" page(s) and clicks on the button "Request invitation" *[(S-1)](#s-1-several-request-invitation-buttons-clicked-multiple-times)* (TODO link). The "Request Invitation" button appears only next to the members who are currently online (see the mockup below). Also, see [UC3 - Browse Listing]() (TODO link).

![Mockup for UC12-Request Invitation: Browse Member Listing to Request Invitation](images/UC12-Request-Invitation-Step-1.png)<br>
**An example mockup of non-member requesting invitation, first step.**

* <a name="12.2"></a>`12.2` On the same page (e.g. using AJAX technology), the system confirms that the invitation request has been delivered to the member (see the mockup below). (TODO - what about the cases of failed delivery requests.)

![Mockup for UC12-Request Invitation: Confirm That Invitation Has Been Sent](images/UC12-Request-Invitation-Confirmation.png)<br>
**An example mockup of the confirmation that request has been sent.**

* <a name="12.3"></a>`12.3` After the member clicks on the button to "Deliver the Code" (see [Use Case "Send Invitation"]() TODO link), the system displays to the non-member the newly generated invitation code with a link/button to complete the registration (see the mockup below). The use case ends.

![Mockup for UC12-Request Invitation: Code Has Been Delivered](images/UC12-Request-Invitation-Code-Delivered.png)<br>
**An example mockup of the newly generated invitation code.**

## Subflows

### S-1. Several "Request Invitation" buttons clicked multiple times.

* <a name="12.4"></a>`12.4` The non-member can click the "Request Invitation" buttons multiple times for many members who are currently online. See requirement [`12.1`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC12-Request-Invitation#12.1).

* <a name="12.5"></a>`12.5` Our system shall deliver the invitation code requests to all members whose "Request Invitation" buttons have been clicked. See also [UC1 - Send Invitation]() (TODO link).

* <a name="12.6"></a>`12.6` The invitation code that is displayed for the non-member to use will originate from the member who was the first one, i.e. the fastest, to click on the button "Deliver the Code". See also the requirement [`12.3`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC12-Request-Invitation#12.3). The use case ends.

### S-2. Request invitation code by posting in the general forum.

TODO - Pending the elaboration of the UC8 - Participate in Forum.

## Alternative Flows

### E-1. Member, to whom request has been sent, is now offline.

* <a name="12.7"></a>`12.7` Our system may not be always capable to respond rapidly, in real-time, with perfect synchronicity, to the member change of presence (online vs. offline). If the non-member sends a request for invitation code to a member who has been online just a moment ago, but the actual presence is in fact now offline, then the invitation code shall not be delivered to the member. See also the requirement 12.8 (TODO link.)

* <a name="12.9"></a>`12.9` In the scenario described in `12.7` above, the system will display an error message on the same page (e.g. using AJAX) so that the non-member can take further action (see the mockup below). The use case continues.

![Mockup for UC12-Request Invitation: The Member is Now Offline](images/UC12-Request-Invitation-Error-Offline-Member.png)<br>
**An example mockup of the error message when the member went offline.**

## System Requirements

* <a name="12.10"></a>`12.10` Display messages in-place, on current pages, as AJAX popups or overlays. Links above in all the places where AJAX is mentioned. (TODO)
* <a name="12.8"></a>`12.8` Our system should be designed and capable of detecting the member's presence online. One possibility is to interface via custom API to [iFlyChat](www.iflychat.com). This issue needs to be further discussed.

## Notes

*This section does not introduce any more requirements, just a variety of notes and comments.* They might be useful as reminders, additional background, and for brainstorming, evolving and designing the use case.

