# Flow of Events for *Log In/Out* Use Case 4

## Brief Description

This use case is carried over from WordPress, BuddyPress and/or BuddyBoss theme default functionalities with a few additional requirements as specified below. Only customized behavior need to be implemented as listed in this document.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
  * [**S-1. User has forgotten password**](#s-1-user-has-forgotten-password)
  * [**S-2. Pre-member logs in**](#s-2-pre-member-logs-in)
* [**Alternative Flows**](#alternative-flows)
  * [**E-1. Login attempt failure**](#e-1-login-attempt-failure)
  * [**E-2. Forgotten password reset**](#e-2-forgotten-password-reset)
* [**Notes**](#notes)  
  
---

## Precondition

None.

## Main Flow

* <a name="4.1"></a>`4.1` <sup>`implemented:` [ASSS-131](https://alphasss.atlassian.net/browse/ASSS-131), [ASSS-132](https://alphasss.atlassian.net/browse/ASSS-132)</sup> 
The use case begins from the home page when a non-member clicks on the Login menu item *or* the Login button in the top right corner of the screen. See the mockup below.

* <a name="4.4"></a>`4.4` <sup>`implemented:` [ASSS-133](https://alphasss.atlassian.net/browse/ASSS-133), [ASSS-134](https://alphasss.atlassian.net/browse/ASSS-134)</sup> 
The following dynamic navigation elements shall be displayed in the log-out state:
  * "Register". This navigation element leads to the registration flow. See *[Use Case 2 - Register](UC2-Register)*
  * "Login". This navigation element continues with this main flow, see *[(4.2)](#4.2)* below.
See the mockup below.

<a href="images/UC4-Log-In-Out-Screen-1.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-1.png" alt="Use Case 4, Log In, Home Page Example Mockup" height="480" width="640" /></a><br>
**An example mockup of home page leading to login screen.** <a href="images/UC4-Log-In-Out-Screen-1.png" target="_blank">(Zoom)</a>

* <a name="4.2"></a>`4.2` <sup>`implemented:` [ASSS-135](https://alphasss.atlassian.net/browse/ASSS-135), [ASSS-136](https://alphasss.atlassian.net/browse/ASSS-136)</sup> 
When the non-member clicks on either one of the two "Log-In" links, he/she is redirected to the WordPress log-in screen. See the mockup below.

* <a name="4.7"></a>`4.7` <sup>`planned:` [ASSS-137](https://alphasss.atlassian.net/browse/ASSS-137)</sup> 
The default WordPress logo shall be replaced with AlphaSSS custom logo. See the mockup below. (TODO: need to hire an artist to create a logo.)

<a href="images/UC4-Log-In-Out-Screen-2.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-2.png" alt="Use Case 4, Default WordPress Login Screen Mockup" height="480" width="640" /></a><br>
**An example mockup of default log-in screen. TODO: Remove the yellow sticky note. Fix this image.** <a href="images/UC4-Log-In-Out-Screen-2.png" target="_blank">(Zoom)</a>

* <a name="4.3"></a>`4.3` <sup>`implemented:` [ASSS-138](https://alphasss.atlassian.net/browse/ASSS-138), [ASSS-139](https://alphasss.atlassian.net/browse/ASSS-139)</sup> 
If the login is successful *[(S-1)](#s-1-user-has-forgotten-password)*, *[(E-1)](#e-1-login-attempt-failure)*, then the WordPress default behavior continues, and the member is redirected to his Wall tab within BuddyPress/ BuddyBoss default user interface *[(S-2)](#s-2-pre-member-logs-in)*. See the mockup below.

<a href="images/UC4-Log-In-Out-Browse-Wall.png" target="_blank"><img src="images/UC4-Log-In-Out-Browse-Wall.png" alt="Use Case 4, Log In/Out successful login, browse the Wall" height="480" width="640" /></a><br>
**An example mockup of login success page – redirecting to the member wall.** <a href="images/UC4-Log-In-Out-Browse-Wall.png" target="_blank">(Zoom)</a>

* <a name="4.5"></a>`4.5` <sup>`implemented:` [ASSS-140](https://alphasss.atlassian.net/browse/ASSS-140)</sup> 
The following dynamic navigation elements shall **not** be displayed in the log-in state. See the mockup below.
  * "Register"
  * "Login"

<a href="images/UC4-Log-In-Out-Screen-3.png" target="_blank"><img src="images/UC4-Log-In-Out-Screen-3.png" alt="Use Case 4, Successful Login State Screen" height="480" width="640" /></a><br>
**An example mockup of successful login state screen.** <a href="images/UC4-Log-In-Out-Screen-3.png" target="_blank">(Zoom)</a>

* <a name="4.13"></a>`4.13` <sup>`planned:` [ASSS-264](https://alphasss.atlassian.net/browse/ASSS-264), [ASSS-265](https://alphasss.atlassian.net/browse/ASSS-265)</sup> 
AlphaSSS shall implement persistent login strategy based on default WordPress/ BuddyPress/ BuddyBoss implementation. For the first software release, there should be no changes. For additional helpful information see the *[Notes](#Notes)* section below.

* <a name="4.6"></a>`4.6` <sup>`implemented:` [ASSS-141](https://alphasss.atlassian.net/browse/ASSS-141)</sup> 
Regardless of the state, the dynamic navigation elements "Logout" shall never be immediately visible as a navigation choice. The only way to perform the logout action is by hovering in the top-right corner of the default WordPress black navigation strip on the nickname or avatar. On the hover event, a menu will appears with the "Log Out" menu selection. After the member chooses the "Log Out" selection (with default redirection, and no customization needed), the use case ends.

## Subflows

### S-1. User has forgotten password

TODO. Because email is not collected (considered a private and personal piece of data), a brand-new strategy for password recovery/ reset must be devised. The following requirement is only temporary and does not solve the inherent problem.

* <a name="4.14"></a>`4.14` <sup>`planned:` [ASSS-266](https://alphasss.atlassian.net/browse/ASSS-266), [ASSS-267](https://alphasss.atlassian.net/browse/ASSS-267)</sup> 
If a user clicks/ taps on the WordPress default "Lost your password?" link, then the user will be redirected to a basic page containing only some image and explanation. See the example mockup below.

<a href="images/UC4-Log-In-Out-Lost-Password-Temp.png" target="_blank"><img src="images/UC4-Log-In-Out-Lost-Password-Temp.png" alt="Use Case 4, Temporary Screen with Explanation for Lost Your Password" height="250" width="640" /></a><br>
**An example mockup of a temporary page explaining what to do when a user loses his/her password.** <a href="images/UC4-Log-In-Out-Lost-Password-Temp.png" target="_blank">(Zoom)</a>

### S-2. Pre-member logs in

* <a name="4.9"></a>`4.9` <sup>`planned:` [ASSS-202](https://alphasss.atlassian.net/browse/ASSS-202), [ASSS-203](https://alphasss.atlassian.net/browse/ASSS-203)</sup> 
Following the pre-member's log in action, she is immediately redirected to the screen where she can submit the invitation code, see also *[Use Case 2 – Register, Main Flow – 2.1](UC2-Register#2.1)*. Note the same exact rules apply to the invitation code validation as listed in *[Use Case 2 – Register, Alternate Flow E-1. Invitation code validation fails](UC2-Register#e-1-invitation-code-validation-fails)*. The use case continues.

* <a name="4.12"></a>`4.12` <sup>`planned:` [ASSS-262](https://alphasss.atlassian.net/browse/ASSS-262), [ASSS-263](https://alphasss.atlassian.net/browse/ASSS-263)</sup> 
The pre-member can also request additional invitation codes by browsing the online member listing. The member listing is displayed when the pre-member clicks/taps on the "Browse" or "request" links. See Use *[Case 12 – Request Invitation, Main Flow](UC12-Request-Invitation#main-flow)*.

* <a name="4.10"></a>`4.10` <sup>`implemented:` [ASSS-204](https://alphasss.atlassian.net/browse/ASSS-204), [ASSS-205](https://alphasss.atlassian.net/browse/ASSS-205)</sup> 
Note that the screen to submit the invitation code following the successful pre-member login action must have different text content from the final step of the registration. Therefore, these i18n key/value pairs are different from the registration flow i18n key/value pairs. See *[Use Case 2 – Register, Main Flow – 2.1](UC2-Register#e-1-invitation-code-validation-fails#2.1)* and the mockup below.

* <a name="4.11"></a>`4.11` <sup>`planned:` [ASSS-206](https://alphasss.atlassian.net/browse/ASSS-206), [ASSS-207](https://alphasss.atlassian.net/browse/ASSS-207)</sup>
 This screen/page is accessible only to logged-in pre-members. It must not be accessible to non-members or regular members.

<a href="images/UC4-Log-In-Out-Pre-Member.png" target="_blank"><img src="images/UC4-Log-In-Out-Pre-Member.png" alt="After a pre-member logs in, the page allows only submission of the invitation code" height="480" width="640" /></a><br>
**An example mockup following pre-member successful login.** <a href="images/UC4-Log-In-Out-Pre-Member.png" target="_blank">(Zoom)</a>

## Alternative Flows

### E-1. Login attempt failure

This is a carryover default WordPress behavior… with one exception. The link "Lost your password?" is not useful to us (TODO: fix this flow), see the Alternative Flow E-2 below.

### E-2. Forgotten password reset

TODO: Edit this flow. This is a significant functional side effect and complication resulting from our decision of not to collect personal and private information, such as email. New ideas must be researched and devised, as yet unknown.

## Notes

The following information is based on my prior readings. These are not user requirements. However, it may be useful in the future, or as additional background info:

* *[Persistent Login Strategy Discussion on StackOverflow](http://stackoverflow.com/questions/244882/what-is-the-best-way-to-implement-remember-me-for-a-website)*.
* [WordPress Persistent Login]( https://wordpress.org/plugins/wp-persistent-login/) plugin. (Not required, just a potential solution to keep in mind.)