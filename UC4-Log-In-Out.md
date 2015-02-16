# Flow of Events for *Log In/Out* Use Case 4

## Brief Description

This use case is carried over from WordPress, BuddyPress and/or BuddyBoss theme default functionalities with a few additional requirements as specified below. Only customized behavior need to be implemented as listed in this document.

## Definitions

* *A __pre-member__ is a user who has partially completed registration  by submitting his nickname and password. However he has not provided a valid invitation code yet; therefore, his registration is incomplete.*  
  
* *A __non-member__ is a user who has never previously registered or who is a registered user, but is presently logged out.*

## Precondition

None.

## Main Flow

* <a name="4.1"></a>`4.1` The use case begins from the home page when a visitor clicks on the Login menu item *or* the Login button in the top right corner of the screen. See the mockup below.

* <a name="4.4"></a>`4.4` The following dynamic navigation elements shall be displayed in the log-out state:
  * "Register". This navigation element leads to the registration flow. See *[Use Case 2 - Register](UC2-Register)*
  * "Login". This navigation element continues with this main flow, see *[(4.2)](#4.2)* below.
See the mockup below.

<a href="images/UC4-Log-In-Out-Screen-1.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-1.png" alt="Use Case 4, Log In, Home Page Example Mockup" /></a><br>
**An example mockup of home page leading to login screen.** <a href="images/UC4-Log-In-Out-Screen-1.png" target="_blank">(Zoom)</a>

* <a name="4.2"></a>`4.2` When the visitor clicks on either one of the two "Log-In" links, he/she is redirected to the WordPress log-in screen. See the mockup below.

* <a name="4.7"></a>`4.7` The default WordPress logo shall be replaced with AlphaSSS custom logo. See the mockup below. (TODO: need to hire an artist to create a logo.)

<a href="images/UC4-Log-In-Out-Screen-2.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-2.png" alt="Use Case 4, Default WordPress Login Screen Mockup" /></a><br>
**An example mockup of default log-in screen.** <a href="images/UC4-Log-In-Out-Screen-2.png" target="_blank">(Zoom)</a>

* <a name="4.3"></a>`4.3` If the login is successful *[(S-1)](#s-1-user-has-forgotten-password)*, *[(E-1)](#e-1-login-attempt-failure)*, then the WordPress default behavior continues, and the member is redirected to his Wall tab within BuddyPress/ BuddyBoss default user interface *[(S-2)](#s-2-pre-member-logs-in)*. See the mockup below.

<a href="images/UC4-Log-In-Out-Browse-Wall.png" target="_blank"><img src="images/UC4-Log-In-Out-Browse-Wall.png" alt="Use Case 4, Log In/Out successful login, browse the Wall" /></a><br>
**An example mockup of login success page – redirecting to the member wall.** <a href="images/UC4-Log-In-Out-Browse-Wall.png" target="_blank">(Zoom)</a>

* <a name="4.5"></a>`4.5` The following dynamic navigation elements shall **not** be displayed in the log-in state. See the mockup below.
  * "Register"
  * "Login"

<a href="images/UC4-Log-In-Out-Screen-3.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-3.png" alt="Use Case 4, Successful Login State Screen" /></a><br>
**An example mockup of successful login state screen.** <a href="images/UC4-Log-In-Out-Screen-3.png" target="_blank">(Zoom)</a>

* <a name="4.6"></a>`4.6` Regardless of the state, the dynamic navigation elements "Logout" shall **never** be immediately visible as a navigation choice. The only way to perform the logout action is  as follows: the member shall hover in the top-right corner of the default BuddyBoss black navigation strip on the nickname or avatar. On the hover event, a menu will appears with the "Log Out" menu selection. After the member chooses the "Log Out" selection, the use case ends.

## Subflows

### S-1. User has forgotten password

TODO. Because email is not collected (considered a private piece of personal data), a new strategy for password recovery/ reset must be devised.

### S-2. Pre-member logs in

* <a name="4.9"></a>`4.9` Following the pre-member's log in action, she is immediately redirected to the screen where she can submit the invitation code, see also *[Use Case 2 – Register, Main Flow – 2.1](UC2-Register#2.1)*. Note the same exact rules apply to the invitation code validation as listed in *[Use Case 2 – Register, Alternate Flow E-1. Invitation code validation fails](UC2-Register#e-1-invitation-code-validation-fails)*. The use case continues.

* <a name="4.12"></a>`4.12` The pre-member can also request additional invitation codes by browsing the online member listing. The member listing is displayed when the pre-member clicks/taps on the "Browse" or "request" links. See Use *[Case 12 – Request Invitation, Main Flow](UC12-Request-Invitation#main-flow)*.

* <a name="4.10"></a>`4.10` Note that the screen to submit the invitation code following the successful pre-member login action must have different text content from the final step of the registration. Therefore, these i18n key/value pairs are different from the registration flow i18n key/value pairs. See *[Use Case 2 – Register, Main Flow – 2.1](UC2-Register#e-1-invitation-code-validation-fails#2.1)* and the mockup below.

* <a name="4.11"></a>`4.11` This screen/page is accessible only to logged-in pre-members. It must not be accessible to non-members or regular members.

<a href="images/UC4-Log-In-Out-Pre-Member.png" target="_blank"><img src="images/UC4-Log-In-Out-Pre-Member.png" alt="After a pre-member logs in, the page allows only submission of the invitation code" /></a><br>
**An example mockup following pre-member successful login.** <a href="images/UC4-Log-In-Out-Pre-Member.png" target="_blank">(Zoom)</a>
### E-1. Login attempt failure

This is a carryover default WordPress behavior… with one exception. The link "Lost your password?" is not useful to us (TODO: should the link even be there, or should we remove it for now?), see the Alternative Flow E-2 below.

### E-2. Forgotten password reset

TODO: This is a significant functional side effect and complication resulting from our decision of not to collect personal and private information, such as email. New ideas must be researched and devised, as yet unknown.
