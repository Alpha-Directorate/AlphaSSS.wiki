# Flow of Events for *Log In/Out* Use Case 4

## Brief Description

This use case is carried over from WordPress, BuddyPress and/or BuddyBoss theme default functionalities with a few additional requirements as specified below. Only customized behavior need to be implemented as listed in this document.

## Precondition

None.

## Main Flow

* <a name="4.1"></a>`4.1` The use case begins from the home page when a visitor clicks on the Login menu item *or* the Login button in the top right corner of the screen. See the mockup below.

* <a name="4.4"></a>`4.4` The following dynamic navigation elements shall be displayed in the log-out state:
  * "Register". This navigation element leads to the registration flow. See *[Use Case 2 - Register](UC2-Register)*
  * "Login". This navigation element continues with this main flow, see *[(4.2)](#4.2)* below.
See the mockup below

<a href="images/UC4-Log-In-Out-Screen-1.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-1.png" alt="Use Case 4, Log In, Home Page Example Mockup" /></a><br>
**An example mockup of home page leading to login screen.** <a href="images/UC4-Log-In-Out-Screen-1.png" target="_blank">(Zoom)</a>

* <a name="4.2"></a>`4.2` When the visitor clicks on either one of the two "Log-In" links, he/she is redirected to the WordPress log-in screen. See the mockup below.

* <a name="4.5"></a>`4.5` The following dynamic navigation elements shall **not** be displayed in the log-in state:
  * "Register".
  * "Login".

* <a name="4.6"></a>`4.6` The dynamic navigation elements "Logout" shall **not** be displayed as a visible AlphaSSS navigation menu choice. The only way to perform the logout action is this: the member shall hover in the top-right corner of the default BuddyBoss black navigation strip with the nickname and avatar. On hover, a menu will appears with the "Log Out" menu selection. After the member chooses the "Log Out" action, the use case ends.

See the mockup below

<a href="images/UC4-Log-In-Out-Screen-2.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-2.png" alt="Use Case 4, Default WordPress Login Screen Mockup" /></a><br>
**An example mockup of default log-in screen.** <a href="images/UC4-Log-In-Out-Screen-2.png" target="_blank">(Zoom)</a>

* <a name="4.3"></a>`4.3` If the login is successful, then the WordPress default behavior continues and the member is redirected to the site theme user interface.

## Subflows

### S-1. User has forgotten password

TODO. Because email is not collected (it is private personal data), a new strategy for password recovery/reset must be devised.

### E-1. Login attempt failure

XXX
