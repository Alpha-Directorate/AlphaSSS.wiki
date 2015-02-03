# Flow of Events for *Invite Someone* Use Case 1

## Brief Description

The only way for a non-member to join AlphaSSS is by invitation. This use case provides a mechanism for a member to invite any non-member to join and become a member.

## Preconditions

* <a name="1.1"></a>`1.1` Only a logged-in member can invite a non-member to join AlphaSSS. Therefore, for this use case to begin, the main flow of the *[Use Case 4 - Register]()<sup>TODO: create</sup>* must have completed successfully.

## Main Flow

* <a name="1.12"></a>`1.12` This use case begins through one of the two distinct scenarios described below:

  1. Send the invitation code automatically, in "real-time", in response to a request from the non-member who is using the system at the same time as the member is. This scenario is described here in the Main Flow.

  1. Generate the invitation code manually and deliver it through some external method of communication (e.g. SMS, email, phone call, Facebook, Twitter etc.) to a non-member. This scenario is described in the *[Subflow S-1](#s-1-send-invitation-code-via-an-external-message)<sup>TODO: fix</sup>* below.

* <a name="1.17"></a>`1.17` In the first scenario, if the invitation request is triggered in "real-time" by a non-member who presses the "Request Invitation" button (see also *[UC12 - Request Invitation](UC12-Request-Invitation#main-flow) <sup>TODO: create</sup>*), then the system shall generate the invitation code automatically with no additional actions required of the member. See the example mockup below. See also *[System Requirements - Invitation Code Generation Rules](#invitation-code-generation-rules) <sup>TODO: fix</sup>* below.

<a href="images/UC1-Invite-Real-Time.png" target="_blank"><img src="images/UC1-Invite-Real-Time.png" alt="Use Case 1, Screen 1, real-time non-member invitation code request" /></a>  
**An example mockup of the "real-time" non-member request with automatic code generation.** <a href="images/UC1-Invite-Real-Time.png" target="_blank">(Enlarge)</a>

* <a name="1.18"></a>`1.18` The invitation message shall appear persistently and cannot be dismissed in any other way except by clicking on the "Deliver the Code" button. If the member does not click the button, and navigates to another page within our domain (for example, by typing a URL in the browser), then the invitation message must immediately pop up on any other page for as long as the member is on our site. *Note: The intent of this requirement is to emphasize the importance of such requests from non-members, and to ensure that they are handled promptly. (Of course, we can do nothing about the user navigating away to another website or closing the browser window.)*

* <a name="1.21"></a>`1.21` The invitation popup message shall automatically disappear if the new member has already registered, and therefore the invitation code is no longer needed. For example, such situation might occur if the non-member receives multiple invitation codes, see *[UC12, S-1. Several "Request Invitation" buttons clicked multiple times](UC12-Request-Invitation#s-1-several-request-invitation-buttons-clicked-multiple-times) <sup>TODO: create</sup>*.

* <a name="1.20"></a>`1.20` After the "Deliver the Code" button has been pressed, the message shall disappear. (These kind of modal popup messages are rather annoying. However, the frictionless registration of new members is overriding the added friction for existing members.) The use case ends.

## Subflows

### S-1. Send invitation code via an external message.

* <a name="1.2"></a>`1.2` This subflow begins when a member navigates to his "Invitations" tab area via the left-side navigation menu. See the example mockup below.

* <a name="1.22"></a>`1.22` The member clicks on the button "Generate Invitation Code" to produce the invite code. See the mockup below.

<a href="images/UC1-Request-Invitation-Generate-Step-1.png" target="_blank"><img src="images/UC1-Request-Invitation-Generate-Step-1.png" alt="Use Case 1, Screen 2, manual invitation generation by the member – step 1" /></a>  
**An example mockup of manual invitation code generation, step 1**. <a href="images/UC1-Request-Invitation-Generate-Step-1.png" target="_blank">(Enlarge.)</a>

* <a name="1.23"></a>`1.23` The system generates a new unique invitation code, and the user interface displays the code dynamically in-place (e.g. using AJAX technology). There should be no redirection to another page. See the mockup below.

<a href="images/UC1-Request-Invitation-Generate-Step-2.png" target="_blank"><img src="images/UC1-Request-Invitation-Generate-Step-2.png" alt=" Use Case 1, Screen 3, manual invitation generation by the member – step 2" /></a>
**An example mockup of manual invitation code generation, step 2** <a href="images/UC1-Request-Invitation-Generate-Step-2.png" target="_blank">(Enlarge.)</a>

* <a name="1.3"></a>`1.3` The member delivers the code to the non-member outside of AlphaSSS system: for example, by email, by phone, by text message, by bike messenger, by owl, by teleportation, etc. We do not care how this happens. The use case ends.
