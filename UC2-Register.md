# Flow of Events for *Register* Use Case 2

## Brief Description

The use case is started by a non-member. It allows him/her to become a new member by providing only a minimum amount of information: invitation code, nickname and password.

## Preconditions

TODO. This use case should probably be unavailable to Members who are currently logged-in. What about a member who are not logged in but the system recognizes a cookie?

## Main Flow

* <a name="2.1"></a>`2.1` The use case begins when a non-member navigates to the first page/screen of the registration flow where he/she can enter the invitation code. This first step is mandatory, and the system must not allow the non-member to bypass this page/screen.

* <a name="2.2"></a>`2.2` The user enters and submits the invitation code into a text field (see mockup below).

![Mockup for UC2-Register: Invitation code submit](images/UC2-Register-Step-1.png)

* <a name="2.3"></a>`2.3` If the code is valid *[(E-1)](#e-1-invitation-code-validation-fails)*, the non-member continues to the second and final step in the registration flow.

* <a name="2.4"></a>`2.4` The user enters and submits the nickname and the password, twice, into text fields (see mockup below).

![Mockup for UC2-Register: Nickname and Password submit](images/UC2-Register-Step-2.png)

* <a name="2.5"></a>`2.5` On the next page, the member registration is confirmed and the nickname and password is displayed (see mockup below).

![Mockup for UC2-Register: Confirmation](images/UC2-Register-Confirmation.png)

* <a name="2.6"></a>`2.6` The member is now registered, this use case ends. Note the member is not logged in at this time. (TODO link to [UC-4 Log In/Out]()).

## Subflows

None.

## Alternative Flows

### E-1. Invitation code validation fails.

* <a name="2.8"></a>`2.8` The invitation code is invalid if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please enter a valid invitation code. If you don't have one, just ask for it."

  1. The code does not match any existing codes in the database:
    * Error message: "This is not a valid inviation code. If you don't have one, just ask for it."

  1. The time elapsed since the code has been generated has exceeded a predefined time limit. (TODO link) *[UC1 Invite Someone]()*
    * Error message: "This code has expired and is no longer valid. Please request a fresh invitation code."

### E-2. Nickname validation fails.

* <a name="2.9"></a>`2.9` The nickname is invalid if:

  1. The field is empty or includes only space character(s).
    * Error message: "Please choose your nickname."

  1. The nickname contains any characters *other* than: case-insensitive letters (a-z), numbers (0-9), dashes (-), underscores (_), apostrophes ('), and periods (.)
    * Error message: "You can use only the following characters: letters (a-z), numbers (0-9), dashes (-), underscores (_), apostrophes ('), and periods (.). Try again please."

  1. The nickname already exists in the database.
    * Error message: "This nickname is already taken. Please choose another one."

### E-3. Password validation fails.

TODO

## Additional System Requirements

* <a name="2.7"></a>`2.7` Use the *Gravity Forms* plugin with the *User Registration* add-on to design and implement this use case. (The plugin and add-on are simple to use, easy to extend with extensive API allowing for almost any kind of customization.)

##Notes

*This section does not constitute any more requirements, just a variety of notes and comments.* The information might be useful for additional background, reminders brainstorming, designing and implementing the use case.

1. The common functionality to reset the forgotten password reset must be done without emailing (a private and personal piece of info). One inspiration that comes to  mind is the idea of a "secret keeper" from the Harry Potter books. However, the magic needs further elaboration to make it viable.
