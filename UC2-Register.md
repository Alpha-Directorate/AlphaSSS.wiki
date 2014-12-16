# Flow of Events for *Register* Use Case 2

## Brief Description

The use case is started by a non-member. It allows him/her to become a member by supplying only a minimum amount of information: invitation code, nickname and password. No personal info is collected.

## Preconditions

This use case can be started by any user who is *not* currently logged in. See the *[UC4 - Log In/Out]()* (TODO link).

## Main Flow

* <a name="2.4"></a>`2.4` The use case begins when a non-member navigates to the first page of the registration flow, where he/she enters and submits the nickname and the password. The password must be submitted twice (see the mockup below).

* <a name="2.12"></a>`2.12` On the first registration page, the non-member must click inside the checkbox to confirm that he/she is of adult age (see the mockup below).

![Mockup for UC2-Register: First Step](images/UC2-Register-Step-1.png)<br>
**An example mockup of the registration first step.**

* <a name="2.11"></a>`2.11` If the nickname and the password are valid, and the age confirmation checkbox is checked *[(E-2)](#e-2-nickname-validation-fails)*, *[(E-3)](#e-3-password-validation-fails)*, *[(E-4)](#e-4-age-confirmation-checkbox-is-not-checked)*, then the non-member continues to the intermediate confirmation page (see the mockup below).

* <a name="2.13"></a>`2.13` On the intermediate confirmation page, the non-member must click inside the checkbox to confirm that he/she has read and understood the text above *[(E-5)](#e-5-nicknamepassword-confirmation-checkbox-is-not-checked)* (see the mockup below).

![Mockup for UC2-Register: Intermediate Confirmation](images/UC2-Register-Confirmation.png)<br>
**An example mockup of the intermediate registration confirmation.**

* <a name="2.1"></a>`2.1` On the next registration page, the non-member enters and submits the invitation code into the text field *[(S-2)](#s-2-limit-number-of-invitation-code-guessing-attempts)*, (see the mockup below).

![Mockup for UC2-Register: Invitation Code Submit](images/UC2-Register-Step-2.png)<br>
**An example mockup of the final registration step.**

* <a name="2.14"></a>`2.14` The non-member is allowed to submit invalid invitation codes a limited number of times during one session *[(E-1)](#e-1-invitation-code-validation-fails)*.

* <a name="2.3"></a>`2.3` If a valid invitation code is entered before reaching the maximum guess limit *[E-6]()* TODO link, then the non-member continues to the final confirmation page (see the mockup below).

![Mockup for UC2-Register: Final Confirmation Page](images/UC2-Register-Final-Confirmation.png)<br>
**An example mockup of the successful registration confirmation.**

* <a name="2.6"></a>`2.6` The member is now registered, and the use case ends. However, the member is *not* logged in at the end of this use case. (TODO link to [UC4 - Log In/Out]()).

## Subflows

### S-1. Pre-populate invitation code.
TODO This subflow takes effect when an online member generates an "instant" invitation code while this non-member is still waiting online. (Needs to be linked to one of the "Invite" use cases. Still elaborating...)

### S-2. Limit number of invitation code guessing attempts

* If a valid invitation code is not entered before reaching the maximum guess limit, then the main flow continues with the requirement [`2.3`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC2-Register#2.3).
## Alternative Flows

### E-1. Invitation code validation fails.

* <a name="2.8"></a>`2.8` The invitation code is *invalid* if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please enter a valid invitation code. If you don't have one, just ask for it."

  1. The code does not match any existing codes in the database:
    * Error message: "This is not a valid inviation code. If you don't have one, just ask for it."

  1. The time elapsed since the code has been generated has exceeded a predefined time limit. (TODO link) *[UC1 Invite Someone]()*.
    * Error message: "This code is older than 24 hours and is no longer valid. Simply request a new invitation code."

![Mockup for UC2-Register: Invitation Code Validation Error](images/UC2-Validation-Invitation-Code.png)<br>
**An example mockup showing an example error.**

### E-2. Nickname validation fails.

* <a name="2.9"></a>`2.9` The nickname is invalid if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please choose your nickname."

  1. The nickname contains any characters *other* than: case-insensitive letters (a-z), numbers (0-9), dashes (-), underscores (_), apostrophes ('), and periods (.)
    * Error message: "You may use only the following characters: letters (a-z), numbers (0-9), dashes (-), underscores (_), apostrophes ('), and periods (.). Try again please."

  1. The nickname already exists in the database.
    * Error message: "This nickname is already taken. Please choose another one."

  See the mockup below.

### E-3. Password validation fails.

* <a name="2.10"></a>`2.10` The password field contains two fields; see requirement [`2.4`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC2-Register#2.4). The password is invalid if:

  1. Both fields are empty.
    * Error message: "Please choose your password."

  1. One password field does not match the other field.
    * Error message: "The 2 passwords do not match. Please try again."

  1. The password strength is less than *"strong"* (the indicator must show *"strong"* for the password to be accepted). The password strength option is available in Gravity Forms by default, but it *must* be enabled [`2.11`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC2-Register#2.11).
    * Error message: "Your password must be strong. It's for your own protection."

  See the mockup below.

### E-4. Age confirmation checkbox is not checked.

  See the mockup below.

![Mockup for UC2-Register: Nickname, Password Validation Errors](images/UC2-Validation-Nickname-Password.png)<br>
**Registration first step -- an example mockup showing example validation errors.**

### E-5. Nickname/password confirmation checkbox is not checked.

![Mockup for UC2-Register: Nickname, Password Confirm Please](images/UC2-Validation-Password-Nonrecoverable.png)<br>
**Confirmation request -- an example mockup showing example validation error.**

### E-6. Maximum number of erroneous code submissions is reached.



## Additional System Requirements

* <a name="2.7"></a>`2.7` Use the *Gravity Forms* plugin with the *User Registration* add-on to design and implement this use case. (The plugin and add-on are simple to use, easy to extend with extensive API allowing for almost any kind of customization.)

* TODO - use calibration constant. Do not hardcode number of guesses so that these values can be easily modified. Default set to 10.

## Notes

*This section does not introduce any more requirements, just a variety of notes and comments.* They might be useful as reminders, additional background, and for brainstorming, designing and implementing the use case.

1. **Note for the future feature. TODO**<br>
The common, and *expected*, user functionality of resetting forgotten passwords must be implemented without emailing (we consider email address as a private and personal piece of info). One inspiration that is percolating to my mind is the idea of the "secret keeper" from J.K. Rowling, Harry Potter series. However, this particular piece of magic needs further elaboration to make it a viable use case scenario.
