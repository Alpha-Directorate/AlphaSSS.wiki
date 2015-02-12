# Flow of Events for *Invite Someone* Use Case 1

## Brief Description

The only way for a non-member to join AlphaSSS is by invitation. This use case provides a mechanism for a member to invite any non-member to join AlphaSSS. See also *[Use Case 12 - Request Invitation]( UC12-Request-Invitation)*.

## Preconditions

* <a name="1.1"></a>`1.1` Only a logged-in member can invite a non-member to join AlphaSSS. Therefore, for this use case to begin, the main flow of the *[Use Case 4 – Log In/Out]() <sup>TODO: create</sup>* must have completed successfully.

## Main Flow

* <a name="1.12"></a>`1.12` This use case begins through one of the two distinct scenarios described below:

  1. Send the invitation code automatically, in "real-time", in response to a request from the non-member who is using the system at the same time as the member is. This scenario is described here in the Main Flow.

  1. Generate the invitation code manually and deliver it through some external method of communication (e.g. SMS, email, phone call, Facebook, Twitter etc.) to a non-member. This scenario is described in the *[Subflow S-1. Send invitation code via an external message](#s-1-send-invitation-code-via-an-external-message)* below.

* <a name="1.17"></a>`1.17` In the first scenario, if the invitation request is triggered in "real-time" by a non-member who presses the "Request Invitation" button (see also *[Use Case 12 - Request Invitation, Main Flow](UC12-Request-Invitation#main-flow)*), then the system shall generate the invitation code automatically with no additional actions required of the member *[(S-2)](#s-2-two or more users request the code)*. See the example mockup below. See also *[System Requirements - Invitation Code Generation Rules](#invitation-code-generation-rules)* below.

<a href="images/UC1-Invite-Real-Time.png" target="_blank"><img src="images/UC1-Invite-Real-Time.png" alt="Use Case 1, Screen 1, real-time non-member invitation code request" /></a><br>
**An example mockup of the "real-time" non-member request with automatic code generation.** <a href="images/UC1-Invite-Real-Time.png" target="_blank">(Zoom)</a>

* <a name="1.18"></a>`1.18` The invitation message ~~shall appear persistently and cannot~~ can be dismissed ~~in any other way except~~ by clicking on the "Deliver the Code" button or the [X] button in the top-right corner of the popup box. ~~If the member does not click the button, and navigates to another page within our domain (for example, by typing a URL in the browser), then the invitation message must immediately pop up on any other page for as long as the member is on our site. *Note: The intent of this requirement is to emphasize the importance of such requests from non-members, and to ensure that they are handled promptly. (Of course, we can do nothing about the user navigating away to another website or closing the browser window.)*~~

* <a name="1.27"></a>`1.27` Note that the member's action of pressing the [X] button is equivalent to his/ her rejection. In other words, this member is not offering the invitation code to the requesting non-member. No feedback message at all shall be presented to the non-member as a response.

* <a name="1.21"></a>`1.21` Any invitation popup message shall automatically disappear if the new member has already registered, and therefore the invitation code is no longer needed. For example, such situation might occur if the non-member receives multiple invitation codes, see *[Use Case 12, Subflow S-1. Several "Request Invitation" buttons clicked](UC12-Request-Invitation#s-1-several-request-invitation-buttons-clicked)*.

* <a name="1.20"></a>`1.20` After the "Deliver the Code" button or the [X] button in the top-right corner of the popup box has been pressed, the message shall disappear. ~~Note these kind of modal popup messages are rather annoying. However, for this user functionality, fast and frictionless registration of new members is overriding the unfortunate added friction for the existing members.~~ The use case ends.

## Subflows

### S-1. Send invitation code via an external message

* <a name="1.2"></a>`1.2` This subflow begins when a member navigates to his "Invitations" tab area via the left-side navigation menu. See the example mockup below.

* <a name="1.22"></a>`1.22` The member clicks on the button "Generate Invitation Code" to produce the invite code. See the mockup below.

<a href="images/UC1-Request-Invitation-Generate-Step-1.png" target="_blank"><img src="images/UC1-Request-Invitation-Generate-Step-1.png" alt="Use Case 1, Screen 2, manual invitation generation by the member – step 1" /></a><br>
**An example mockup of manual invitation code generation, step 1**. <a href="images/UC1-Request-Invitation-Generate-Step-1.png" target="_blank">(Zoom)</a>

* <a name="1.23"></a>`1.23` The system generates a new unique invitation code, and the user interface displays the code dynamically in-place (e.g. using AJAX technology). There should be no redirection to another page. See the mockup below.

<a href="images/UC1-Request-Invitation-Generate-Step-2.png" target="_blank"><img src="images/UC1-Request-Invitation-Generate-Step-2.png" alt=" Use Case 1, Screen 3, manual invitation generation by the member – step 2" /></a><br>
**An example mockup of manual invitation code generation, step 2.** <a href="images/UC1-Request-Invitation-Generate-Step-2.png" target="_blank">(Zoom)</a>

* <a name="1.3"></a>`1.3` The member can now deliver the code to the non-member via any means he/she chooses: by email, by phone, by text message, by bike messenger, by owl, by teleportation, etc. *Note that this item* `1.3` *is not truly our requirement since all the functionality occurs outside the AlphaSSS system*. The use case ends.

### S-2. Two or more users request the code

* <a name="1.24"></a>`1.24` If two or more members request the invitation code of the same member in close succession, then the system shall internally queue their requests in the sequential order based on their time of events (first come, first served).

* <a name="1.26"></a>`1.26` After the first popup has been displayed – see also *[(1.18)](#1.18)*, *[(1.21)](#1.21)*, *[(1.20)](#1.20)* and *[(1.27)](#1.27)* above – then the user interface shall close the first popup, and display the next one, and continue this process until all the queued code request messages have been dismissed either by pressing on the "[X]" close button or "Deliver the Code" button. See the mockup below. The use case ends.

<a href="images/UC1-Request-Invitation-Generate-Multiple.png" target="_blank"><img src="images/UC1-Request-Invitation-Generate-Multiple.png" alt="Use Case 1, Subflow S-2, example of the next code request popup displayed after the first has been dismissed" /></a><br>
**An example mockup of the next code request popup displayed after the previous one has been dismissed.** <a href="images/UC1-Request-Invitation-Generate-Multiple.png" target="_blank">(Zoom)</a>

## Alternative Flows

### E-1. A member cannot generate a valid code to invite himself/herself

*TODO: stub*  

## System Requirements

### Invitation Code Generation Rules

* <a name="1.4"></a>`1.4` A high-level of security is *not* a high priority for automatic codes generation. Invitation code strings should be short and simple. The basic string generation rules are as follows:

 * Length: 4-characters long.
 * Random combination of only these characters: 0-9, A-Z
 * The UI should display all letters in the codes as capitals.
 * The code is always case insensitive, for example, 'abc1' is identical to 'aBC1'. See also *[Use Case 2 - Register, Alternate Flow E-1. Invitation code validation fails]( UC2-Register#e-1-invitation-code-validation-fails)*.

* <a name="1.5"></a>`1.5` A member can generate one code at a time for each click on a button. There are no restrictions on how many codes can a member generate in any single session. However, there will be no bulk generation functionality, whereas a set of multiple invitation codes are generated with each single click.

* <a name="1.6"></a>`1.6` Each invitation code shall be unique. After a code value has been generated and displayed once, the same value may never be generated again – regardless if this code has been used or not.

* <a name="1.7"></a>`1.7` In the future, after the large number of available unique codes have been exhausted, the length of the invitation code strings can increase to 5 (then 6, then 7, etc.). Note there are approximately [1.7 million](http://math.stackexchange.com/questions/605450/using-the-english-alphabet-a-z-and-digits-0-9-how-many-combinations-are-possibl) 4-character-long invitation code combinations.

* <a name="1.8"></a>`1.8` Any existing invitation code must be invalidated (see `1.6`, above) after it has been used to complete a new member registration.

* <a name="1.9"></a>`1.9` Any existing invitation code must be invalidated (see 1.6, above) if it has not been used to register a new member within 24 hours from the time of its generation.

* <a name="1.25"></a>`1.25` The code expiration time should be a calibratable so that it is easy to adjust it in the future. Do not hard-code the value. Code "defensively" to avoid potential future bugs.

* <a name="1.10"></a>`1.10` Any code, and its associated information, must be recorded in the database. Here's a minimum set of information to be stored: the non-member who requested the code, the member who was invited using the code, the non-member who used the code to complete registration, date-time generated, date-time expired. The information will be used for the purpose of *[Use Case 11 - Grow Reputation]() <sup>TODO: create</sup>*.

## Notes

The following information is based on my prior research. *These are not requirements – just a few related notes.* They might be useful as some additional background while brainstorming, designing and implementing this use case.

1. [Easy Invitation Codes]( https://wordpress.org/plugins/baw-invitation-codes/) plugin. It is no longer maintained by the developer. Therefore, it should not be relied upon for the purpose of our project. However, a code inspection might be useful to help us expand or brainstorm the ideas.
1. [CM Invitation codes]( https://www.cminds.com/cmdownloads/cm-invitation-codes/). I know nothing about this site or its author. Little information is provided.
1. [Viral Invites]( http://pluginferno.com/products/viral-invites/). Looks quite interesting. The plugin is not free, but we can purchase it if we believe it might be useful. There is a [refund policy]( http://pluginferno.com/about/).
1. [Invitation codes combinations number](http://math.stackexchange.com/questions/605450/using-the-english-alphabet-a-z-and-digits-0-9-how-many-combinations-are-possibl). For the lazy ones (like me), that's the math showing the total number of unique invitation code combinations.
1. [Example of tabular UI at 1:15]( https://www.youtube.com/watch?v=u6_zl1nj3cs). The plugin Pie Register is not much useful for us for the purpose of this use case. But they are using invitation codes. I put it here because the UI looks good. That's the basic idea.