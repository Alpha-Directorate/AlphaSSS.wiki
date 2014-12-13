# Flow of Events for *Register* Use Case 2

## Brief Description

The use case is started by a non-member. It allows him/her to become a new member by providing only a minimum amount of information: invitation code, nickname and password.

## Preconditions

This use case can be started by any user who is *not* currently logged in. See the *[UC4 - Log In/Out]()* (TODO link).

## Main Flow

* <a name="2.1"></a>`2.1` The use case begins when a non-member navigates to the first page/screen of the registration flow where he/she can enter the invitation code. This first step is mandatory, and the system must not allow the non-member to bypass this page/screen.

* <a name="2.2"></a>`2.2` The user enters and submits the invitation code into a text field (see the mockup below).

![Mockup for UC2-Register: Invitation code submit](images/UC2-Register-Step-1.png)<br>
**An example mockup of the registration first step.**

* <a name="2.3"></a>`2.3` If the code is valid *[(E-1)](#e-1-invitation-code-validation-fails)*, the non-member continues to the second and final step in the registration flow.

* <a name="2.4"></a>`2.4` The user enters and submits the nickname and the password -- the password must be submitted twice (see the mockup below).

![Mockup for UC2-Register: Nickname and Password submit](images/UC2-Register-Step-2.png)<br>
**An example mockup of the registration second step.**

* <a name="2.11"></a>`2.11` If the nickname and the password are valid *[(E-2)](#e-2-nickname-validation-fails)*, *[(E-3)](#e-3-password-validation-fails)*, the non-member continues to the confirmation page/screen. 

* <a name="2.5"></a>`2.5` On the next page/screen, the member registration is confirmed and both the nickname and password are displayed (see the mockup below).

![Mockup for UC2-Register: Confirmation](images/UC2-Register-Confirmation.png)<br>
**An example mockup of the registration confirmation.**

* <a name="2.6"></a>`2.6` The member is now registered, and the use case ends. However, the member is *not* logged in at the end of this use case. (TODO link to [UC4 - Log In/Out]()).

## Subflows

None.

## Alternative Flows

### E-1. Invitation code validation fails.

* <a name="2.8"></a>`2.8` The invitation code is *invalid* if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please enter a valid invitation code. If you don't have one, just ask for it."

  1. The code does not match any existing codes in the database:
    * Error message: "This is not a valid inviation code. If you don't have one, just ask for it."

  1. The time elapsed since the code has been generated has exceeded a predefined time limit. (TODO link) *[UC1 Invite Someone]()*.
    * Error message: "This code has expired and is no longer valid. Please request a fresh invitation code."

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

### E-3. Password validation fails.

* <a name="2.10"></a>`2.10` The password field contains two fields; see requirement [`2.4`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC2-Register#2.4). The password is invalid if:

  1. Both fields are empty.
    * Error message: "Please choose your password."

  1. One password field does not match the other field.
    * Error message: "The 2 passwords do not match. Please try again."

  1. The password strength is less than *"strong"* (the indicator must show *"strong"* for the password to be accepted). The password strength option is available in Gravity Forms by default, but it *must* be enabled [`2.11`](https://github.com/alpha-social-club/alpha-social-development/wiki/UC2-Register#2.11).
    * Error message: "Your password must really be strong. It is for your own protection."

![Mockup for UC2-Register: Nickname, Password Validation Errors](images/UC2-Validation-Nickname-Password.png)<br>
**An example mockup showing example errors.**

## Additional System Requirements

* <a name="2.7"></a>`2.7` Use the *Gravity Forms* plugin with the *User Registration* add-on to design and implement this use case. (The plugin and add-on are simple to use, easy to extend with extensive API allowing for almost any kind of customization.)

## Notes

*This section does not introduce any more requirements, just a variety of notes and comments.* They might be useful as reminders, additional background, and for brainstorming, designing and implementing the use case.

1. The common (and expected) user functionality of resetting forgotten passwords must be implemented without emailing (considered as private and personal piece of info). One inspiration that comes to  my mind is the idea of the "secret keeper" from J.K. Rowling, Harry Potter books. However, this particular piece of magic needs further elaboration to make it a viable use case scenario. TODO.
