# Flow of Events for *Register* Use Case 2
<br>
<br>
_Note this document is no longer maintained here. See the [AlphaSSS Confluence wiki](https://alphasss.atlassian.net/wiki/display/REQ/Use+Case+2+-+Register) for any further documentation updates._
<br>
<br>
## Brief Description

The use case allows a non-member to become a member by providing only a minimum amount of necessary information: nickname and password. To join AlphaSSS, one must have an invitation code. Personal information is **not** collected.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
  * [**S-1. Pre-member submits invitation code at a later time**](#s-1-pre-member-submits-invitation-code-at-a-later-time)
* [**Alternative Flows**](#alternative-flows)
  * [**E-1. Invitation code validation fails**](#e-1-invitation-code-validation-fails)
  * [**E-2. Nickname validation fails**](#e-2-nickname-validation-fails)
  * [**E-3. Password validation fails**](#e-3-password-validation-fails)
  * [**E-4. Age confirmation checkbox is not checked**](#e-4-age-confirmation-checkbox-is-not-checked)
  * [**E-5. Nickname/password confirmation checkbox is not checked**](#e-5-nicknamepassword-confirmation-checkbox-is-not-checked)
  * [**E-6. Maximum limit number of code guessing attempts is exceeded**](#e-6-maximum-limit-number-of-code-guessing-attempts-is-exceeded)
* [**System Requirements**](#system-requirements)
* [**Notes**](#notes)  
  
---

## Preconditions

* <a name="2.25"></a>`2.25` <sup>`implemented:` [ASSS-13](https://alphasss.atlassian.net/browse/ASSS-13), [ASSS-14](https://alphasss.atlassian.net/browse/ASSS-14)</sup> 
This use case can be started by a non-member (see [definitions](Definitions). In fact, since we do not subscribe to the rule *"one account per one person"*, any existing member (or pre-member) may log out and start the registration use case again to create a new, separate membership account. See also *[UC4 - Log In/Out, Subflow S-2. Pre-member logs in](UC4-Log-In-Out#s-2-pre-member-logs-in)*.

## Main Flow

* <a name="2.4"></a>`2.4` <sup>`implemented:` [ASSS-11](https://alphasss.atlassian.net/browse/ASSS-11), [ASSS-12](https://alphasss.atlassian.net/browse/ASSS-12)</sup> 
The use case begins when a non-member navigates to the first page of the registration flow, where she types and submits the following information into the input fields:
  * nickname,
  * password.  
The password must be submitted twice (see the mockup below).

* <a name="2.12"></a>`2.12` <sup>`implemented:` [ASSS-11](https://alphasss.atlassian.net/browse/ASSS-11), [ASSS-12](https://alphasss.atlassian.net/browse/ASSS-12)</sup> 
On the first registration page, the non-member must click inside the checkbox to certify that she is of a minimum acceptable age (see the mockup below).  
*TODO: must define what's the minimum acceptable age.*

<a href="images/UC2-Register-Step-1.png" target="_blank"><img src="images/UC2-Register-Step-1.png" alt="Use Case 2, Register Step 1" height="479" width="640" /></a><br>
**An example mockup of the registration flow first step.** <a href="images/UC2-Register-Step-1.png" target="_blank">(Zoom)</a>

* <a name="2.11"></a>`2.11` <sup>`implemented:` [ASSS-21](https://alphasss.atlassian.net/browse/ASSS-21), [ASSS-22](https://alphasss.atlassian.net/browse/ASSS-22)</sup> 
Upon clicking/ tapping the "Next" button, if the nickname and the password are valid, and the age confirmation checkbox is checked *[(E-2)](#e-2-nickname-validation-fails)*, *[(E-3)](#e-3-password-validation-fails)*, *[(E-4)](#e-4-age-confirmation-checkbox-is-not-checked)*; then the non-member continues to the final registration step (see the mockup below).

* <a name="2.13"></a>`2.13` <sup>`implemented:` [ASSS-21](https://alphasss.atlassian.net/browse/ASSS-21), [ASSS-22](https://alphasss.atlassian.net/browse/ASSS-22)</sup> 
On the intermediate confirmation page, the non-member must click inside the checkbox to confirm that he/she has read and understood the text above *[(E-5)](#e-5-nicknamepassword-confirmation-checkbox-is-not-checked)* (see the mockup below).

<a href="images/UC2-Register-Confirmation.png" target="_blank"><img src="images/UC2-Register-Confirmation.png" alt="Use Case 2 Registration, intermediate confirmation." height="479" width="640" /></a><br>
**An example mockup of the intermediate registration confirmation.** <a href="images/UC2-Register-Confirmation.png" target="_blank">(Zoom)</a>

* <a name="2.29"></a>`2.29` <sup>`implemented:` [ASSS-142](https://alphasss.atlassian.net/browse/ASSS-142), [ASSS-143](https://alphasss.atlassian.net/browse/ASSS-143)</sup> 
After the non-member clicks on the "Next" button and proceeds to the final registration page (see the mockup below), the non-member now becomes a *pre-member* (see the [definitions](#Definitions)).

* <a name="2.1"></a>`2.1` <sup>`implemented:` [ASSS-25](https://alphasss.atlassian.net/browse/ASSS-25), [ASSS-26](https://alphasss.atlassian.net/browse/ASSS-26)</sup> 
On the final registration page, the pre-member enters and submits the invitation code into the text field (see the mockup below).

* <a name="2.31"></a>`2.31` <sup>`implemented:` [ASSS-303](https://alphasss.atlassian.net/browse/ASSS-303), [ASSS-304](https://alphasss.atlassian.net/browse/ASSS-304)</sup> 
In the event the pre-member does not have an invitation code, she can request it from any member who is currently online by clicking on the link "members online", see the *[Use Case 12 - Request Invitation, Main Flow](UC12-Request-Invitation#main-flow)*. The "Finish" button should be positioned directly below the text input field. See the example mockup below. Also see the *[Use Case 12 - Request Invitation, Subflow S-4. Request the AlphaSSS team to provide invitation code](UC12-Request-Invitation#s-4-request-the-alphasss-team-to-provide-invitation-code)* for a special case handling of this functionality. 

<a href="images/UC2-Register-Step-2.png" target="_blank"><img src="images/UC2-Register-Step-2.png" alt="Use Case 2, Register Step 2, submit invitation code" height="480" width="640" /></a><br>
**An example mockup of the final registration step – invitation code submit.** <a href="images/UC2-Register-Step-2.png" target="_blank">(Zoom)</a>

* <a name="2.14"></a>`2.14` <sup>`implemented:` [ASSS-25](https://alphasss.atlassian.net/browse/ASSS-25), [ASSS-26](https://alphasss.atlassian.net/browse/ASSS-26)</sup> 
The pre-member is allowed to submit invalid invitation codes a limited number of times during one session *[(E-1)](#e-1-invitation-code-validation-fails)*.

* <a name="2.3"></a>`2.3` <sup>`implemented:` [ASSS-27](https://alphasss.atlassian.net/browse/ASSS-27), [ASSS-32](https://alphasss.atlassian.net/browse/ASSS-32)</sup> 
If a valid invitation code is entered before reaching the maximum guesses number limit *[(E-6)](#e-6-maximum-limit-number-of-code-guessing-attempts-is-exceeded)*, then the pre-member continues to the final confirmation page (see the mockup below).

<a href="images/UC2-Register-Final-Confirmation.png" target="_blank"><img src="images/UC2-Register-Final-Confirmation.png" alt="Use Case 2 Registration, final confirmation." height="480" width="640" /></a><br>
**An example mockup of the successful registration confirmation.** <a href="images/UC2-Register-Final-Confirmation.png" target="_blank">(Zoom)</a>

* <a name="2.6"></a>`2.6` <sup>`implemented:` [ASSS-27](https://alphasss.atlassian.net/browse/ASSS-27), [ASSS-32](https://alphasss.atlassian.net/browse/ASSS-32)</sup> 
At this juncture, the member has been registered. However, the member is *not* yet logged-in. The action of clicking on the button "Proceed to Login" (see the mockup above) will redirect him to the default log-in screen *[Use Case 4 - Log In/Out, Main Flow - 4.2](UC4-Log-In-Out#4.2)*.

## Subflows

### S-1. Pre-member submits invitation code at a later time

* <a name="2.26"></a>`2.26` <sup>`implemented:` [ASSS-3](https://alphasss.atlassian.net/browse/ASSS-3), [ASSS-4](https://alphasss.atlassian.net/browse/ASSS-4)</sup> 
If the non-member successfully completes the main flow sequence of the following steps listed above: *[(2.4)](#2.4)*, *[(2.12)](#2.12)*, *[(2.11)](#2.11)* and *[(2.13)](#2.13)*; then his status changes to pre-member, and he should be able to log in to the site at any future time, see also *[Use Case 4 - Log In/Out, Subflow S-2. Pre-member logs in](UC4-Log-In-Out#s-2-pre-member-logs-in)*. However, until he/she submits the valid invitation code, this pre-member can only log in to check if he/she has received an invitation code, and then use it to complete the final registration step. See the example mockup below.

* <a name="2.30"></a>`2.30` <sup>`implemented:` [ASSS-146](https://alphasss.atlassian.net/browse/ASSS-146), [ASSS-147](https://alphasss.atlassian.net/browse/ASSS-147)</sup> 
The system shall display all the invitation codes and the nicknames of the members and invitation codes that were sent to the pre-member. The inserted message with all the expired and valid invitation code(s) should be displayed. The expired code messages should be presented in different styles than the valid invitation code messages. The system will indicate in the message how long ago the message was received. See the example mockup below, and also note the desired time formatting shown in the example.

<a href="images/UC2-Register-Subflow-S1-Invitation-Code.png" target="_blank"><img src="images/UC2-Register-Subflow-S1-Invitation-Code.png" alt="Use Case 2, Register Step 2, Pre-member logs-in to submit invitation code" height="568" width="640" /></a><br>
**An example mockup of a pre-member login action to check invitation codes.** <a href="images/UC2-Register-Subflow-S1-Invitation-Code.png" target="_blank">(Zoom)</a>

* <a name="2.27"></a>`2.27` <sup>`implemented:` [ASSS-3](https://alphasss.atlassian.net/browse/ASSS-3), [ASSS-4](https://alphasss.atlassian.net/browse/ASSS-4)</sup> 
This subflow continues with the main flow requirements *[(2.1)](#2.1)*, *[(2.14)](#2.14)*, *[(2.3)](#2.3)* and *[(2.6)](#2.6)*.

## Alternative Flows

### E-1. Invitation code validation fails

* <a name="2.28"></a>`2.28` <sup>`implemented:` [ASSS-144](https://alphasss.atlassian.net/browse/ASSS-144), [ASSS-145](https://alphasss.atlassian.net/browse/ASSS-145)</sup> 
*Before* testing any invitation code validation rules, see *[(2.8)](#2.8)* below, the system shall *first* remove any blank space characters from the user input. (So for example: a user input string: "   X YZ  7 " is converted to "XYZ7" before validation can begin).

* <a name="2.8"></a>`2.8` <sup>`implemented:` [ASSS-34](https://alphasss.atlassian.net/browse/ASSS-34), [ASSS-35](https://alphasss.atlassian.net/browse/ASSS-35)</sup> 
The invitation code is *invalid* if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please enter a valid invitation code. If you don't have one, just ask for it."

  1. The code does not match, *case-insensitive*, any existing and valid codes in the database:
    * Error message: "This is not a valid invitation code. If you don't have one, just ask for it."

  1. The time elapsed since the code has been generated has exceeded a predefined time limit. See also UC1 Invite Someone > System Requirements > Invitation Code Generation Rules, requirements *[(1.9)](UC1-Invite-Someone.md#1.9)* and *[(1.25)](UC1-Invite-Someone.md#1.25)*.
    * Error message: "This code is older than 24 hours, and is no longer valid. Simply request a new invitation code."

  See the mockup below.

* <a name="2.24"></a>`2.24` <sup>`implemented:` [ASSS-34](https://alphasss.atlassian.net/browse/ASSS-34), [ASSS-35](https://alphasss.atlassian.net/browse/ASSS-35)</sup> 
The pre-member re-enters the invitation code. The use case continues.

<a href="images/UC2-Validation-Invitation-Code.png" target="_blank"><img src="images/UC2-Validation-Invitation-Code.png" alt="Use Case 2, Register, Invitation Code Validation Error example" height="480" width="640" /></a><br>
**An example mockup showing an invitation code validation error.** <a href="images/UC2-Validation-Invitation-Code.png" target="_blank">(Zoom)</a>

### E-2. Nickname validation fails

* <a name="2.9"></a>`2.9` <sup>`implemented:` [ASSS-15](https://alphasss.atlassian.net/browse/ASSS-15), [ASSS-16](https://alphasss.atlassian.net/browse/ASSS-16)</sup> 
The nickname is invalid if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please choose your nickname."

  1. The nickname contains any characters *other* than: case-insensitive letters (a-z), numbers (0-9), dashes (-), underscores (_), apostrophes ('), and periods (.)
    * Error message: "You may use only the following characters: letters (a-z), numbers (0-9), dashes (-), underscores (_), apostrophes ('), and periods (.). Try again please."

  1. The nickname, *case-insensitive*, already exists in the database.
    * Error message: "This nickname is already taken. Please choose another one."

  See the mockup below.

* <a name="2.20"></a>`2.20` The non-member can re-enter the nickname. The use case continues.

### E-3. Password validation fails

* <a name="2.10"></a>`2.10` <sup>`implemented:` [ASSS-17](https://alphasss.atlassian.net/browse/ASSS-17), [ASSS-18](https://alphasss.atlassian.net/browse/ASSS-18)</sup> 
The password field contains two fields; see requirement *[(2.4)](#2.4)* above. The password is invalid if:

  1. Both fields are empty.
    * Error message: "Please choose your password."

  1. One password field does not match the other field.
    * Error message: "The 2 passwords do not match. Please try again."

  1. The password strength is less than *"strong"* (in other words, the indicator must be *"strong"* for the password to be accepted). The password strength option is available in Gravity Forms by default, but it must be enabled, see also the requirement *[(2.11)](#2.11)* above.
    * Error message: "Your password must be strong. It's for your own protection."

  See the mockup below.

* <a name="2.21"></a>`2.21` <sup>`implemented:` [ASSS-17](https://alphasss.atlassian.net/browse/ASSS-17), [ASSS-18](https://alphasss.atlassian.net/browse/ASSS-18)</sup> 
The non-member re-enters the password. The use case continues.

### E-4. Age confirmation checkbox is not checked

* <a name="2.15"></a>`2.15` <sup>`implemented:` [ASSS-19](https://alphasss.atlassian.net/browse/ASSS-19), [ASSS-20](https://alphasss.atlassian.net/browse/ASSS-20)</sup> 
The age confirmation checkbox must be checked before continuing to the next step.
    * Error message: "Please confirm if you are at least 21-years of age?"

  See the mockup below.

<a href="images/UC2-Validation-Nickname-Password.png" target="_blank"><img src="images/UC2-Validation-Nickname-Password.png" alt="Use Case 2, Register, Nickname, Password Validation Error messages example" height="605" width="640" /></a><br>
**Registration first step -- an example mockup showing multiple validation errors: E-2, E-3, E-4.** <a href="images/UC2-Validation-Nickname-Password.png" target="_blank">(Zoom)</a>

* <a name="2.22"></a>`2.22` <sup>`implemented:` [ASSS-19](https://alphasss.atlassian.net/browse/ASSS-19), [ASSS-20](https://alphasss.atlassian.net/browse/ASSS-20)</sup> 
The non-member re-enters the checkbox. The use case continues.

### E-5. Nickname/password confirmation checkbox is not checked

* <a name="2.16"></a>`2.16` <sup>`implemented:` [ASSS-23](https://alphasss.atlassian.net/browse/ASSS-23), [ASSS-24](https://alphasss.atlassian.net/browse/ASSS-24)</sup> 
The nickname/password confirmation checkbox must be checked before continuing to the next step.
    * Error message: "Please confirm you have written down or memorized your nickname/password? You are anonymous, and we cannot recover your lost login info."

  See the mockup below.

<a href="images/UC2-Validation-Password-Nonrecoverable.png" target="_blank"><img src="images/UC2-Validation-Password-Nonrecoverable.png" alt="Use Case 2, Register, Confirmation checkbox validation error" height="480" width="640" /></a><br>
**Registration first step -- an example mockup with checkbox validation error** <a href="images/UC2-Validation-Password-Nonrecoverable.png" target="_blank">(Zoom)</a>

* <a name="2.23"></a>`2.23` <sup>`implemented:` [ASSS-23](https://alphasss.atlassian.net/browse/ASSS-23), [ASSS-24](https://alphasss.atlassian.net/browse/ASSS-24)</sup> 
The non-member re-enters the checkbox. The use case continues.

### E-6. Maximum limit number of code guessing attempts is exceeded

* <a name="2.17"></a>`2.17` <sup>`implemented:` [ASSS-36](https://alphasss.atlassian.net/browse/ASSS-36), [ASSS-37](https://alphasss.atlassian.net/browse/ASSS-37)</sup> 
A pre-member has a limited number of invitation code guessing attempts, or errors, that he/she can generate during a single session. (The purpose of this requirement is to discourage users from excessive guessing, or brute-force hacking attacks.)

* <a name="2.18"></a>`2.18` <sup>`implemented:` [ASSS-36](https://alphasss.atlassian.net/browse/ASSS-36), [ASSS-37](https://alphasss.atlassian.net/browse/ASSS-37)</sup> 
If the number of invitation code erroneous submissions *[(E-1)](#e-1-invitation-code-validation-fails)* exceeds a predefined maximum limit, then a new page is displayed with instructions how to obtain a new code and a link/button to "Request Invitation Code", see *[(12.13)](UC12-Request-Invitation.md#12.13)*. Also see requirement *[(2.19)](#2.19)* directly below. The use case ends.

See the mockup below.

<a href="images/UC2-Validation-Excessive-Code-Guessing.png" target="_blank"><img src="images/UC2-Validation-Excessive-Code-Guessing.png" alt="Use Case 2, Register, Too Many Guess Attempts" height="480" width="640" /></a><br>
**Too many guessing attempts -- an example mockup with advice and button.** <a href="images/UC2-Validation-Excessive-Code-Guessing.png" target="_blank">(Zoom)</a>

## System Requirements

* <a name="2.7"></a>`2.7` <sup>`implemented:` [ASSS-38](https://alphasss.atlassian.net/browse/ASSS-38)</sup> 
Use the *Gravity Forms* plugin with the *User Registration* add-on to design and implement this use case. (The plugin and add-on are simple to use, easy to extend with extensive API allowing for almost any kind of customization.)

* <a name="2.19"></a>`2.19` <sup>`implemented:` [ASSS-36](https://alphasss.atlassian.net/browse/ASSS-36), [ASSS-37](https://alphasss.atlassian.net/browse/ASSS-37)</sup> 
For the alternative flow *[(E-6)](#e-6-maximum-limit-number-of-code-guessing-attempts-is-exceeded)* use a calibration constant to limit the guessing attempts number. This improves code readability, and makes system tuning easier. Set the value to 10 guesses for now.

## Notes

*This section does not introduce any more requirements, just a variety of notes and comments.* They might be useful as reminders, additional background, and for brainstorming, or evolving and designing the use case.

1. **Note for the future.**  
The commonly-expected user functionality of resetting forgotten passwords must be implemented without email (since we believe email addresses are *private and personal* pieces of information which we do ask for). One inspiration that tickles my fancy is the idea of the *"secret keeper"* from J.K. Rowling's, Harry Potter and The Order of Phoenix. However, this particular piece of magic needs further elaboration to make it a viable use case scenario. As usual, the devil is in the detail.