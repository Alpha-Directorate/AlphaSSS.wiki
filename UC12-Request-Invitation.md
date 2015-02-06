## Brief Description

The only way for a non-member to join AlphaSSS is by invitation. This use case provides a mechanism for a non-member to request an invitation code to join AlphaSSS. See also *[Use Case 1 - Invite Someone](UC1-Invite-Someone)*.

## Preconditions

* <a name="12.11"></a>`12.11` This use case can be started by any user who is *not* currently logged-in, see *[UC4 - Log In/Out]() <sup>TODO: create</sup>*. The primary purpose of the use case is for the non-member to request invitation code. Note that there is no rule "one account per one person". Therefore, any member can log out and start *[UC2 - Register]() <sup>TODO: create</sup>* use case to create a new and distinct membership account (provided of course that he/she has a valid invitation code).

## Main Flow

* <a name="12.1"></a>`12.1` The use case begins when a non-member browses the members listing and clicks on the button "Request invitation" *[(S-1)](#s-1-several-request-invitation-buttons-clicked)*, see the mockup below. See also *[UC3 - Browse Listing]() <sup>TODO: create</sup>*.

* <a name="12.13"></a>`12.13` While a non-member is browsing the member listings or profiles, the buttons "Request Invitation" should appear next to the nickname/ avatar of all the online members, see the mockup below. See also *[System Requirement - 12.8](#12.8) <sup>TODO: link</sup>* below.

<a href="images/UC12-Request-Invitation-Step-1.png" target="_blank"><img src="images/UC12-Request-Invitation-Step-1.png" alt="Use Case 12, Screen 1, request invitation, step 1" /></a><br>
**An example mockup of non-member requesting invitation.** <a href="images/UC12-Request-Invitation-Step-1.png" target="_blank">(Enlarge.)</a>

* <a name="12.14"></a>`12.14` The button "Request Invitation" must never appear anywhere on the site for any *logged-in* member who is browsing the site.

* <a name="12.2"></a>`12.2` After the non-member clicks the "Request Invitation" button, the system shall attempt in "real-time" to deliver the message to the the requested member. A confirmation is displayed on the same page to show that the invitation request has been sent. See also the *[System Requirement - 12.10](#12.10)* and *[E-1](#e-1-member-to-whom-request-has-been-sent-is-now-offline)* below.

<a href="images/UC12-Request-Invitation-Confirmation.png" target="_blank"><img src="images/UC12-Request-Invitation-Confirmation.png" alt="Use Case 12, Screen 2, confirmation that request has been sent." /></a><br>
**An example mockup of the confirmation that request has been sent.** <sup>TODO: fix mockup</sup> <a href="images/UC12-Request-Invitation-Confirmation.png" target="_blank">(Enlarge.)</a>

* <a name="12.3"></a>`12.3` After the member clicks on the button to "Deliver the Code", see *[UC1 - Invite Someone, Requirement 1.18](UC1-Invite-Someone#1.18) <sup>TODO: link</sup>*, the system displays to the non-member the newly generated invitation code with a link/button to complete the registration, see an example mockup below. The use case ends.

<a href="images/UC12-Request-Invitation-Code-Delivered.png" target="_blank"><img src="images/UC12-Request-Invitation-Code-Delivered.png" alt="Use Case 12, Screen 2, confirmation that request has been sent." /></a><br> 
**An example mockup of the newly generated invitation code.** 
<a href="images/UC12-Request-Invitation-Code-Delivered.png" target="_blank">(Enlarge.)</a>

## Subflows

### S-1. Several "Request Invitation" buttons clicked
