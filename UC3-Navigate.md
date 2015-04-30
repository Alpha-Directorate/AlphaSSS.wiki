# Flow of Events for *Navigate* Use Case 3
<br>
<br>
_Note this document is no longer maintained here. See the [AlphaSSS Confluence wiki](https://alphasss.atlassian.net/wiki/display/REQ/Use+Case+3+-+Navigate) for any further documentation updates._
<br>
<br>
## Brief Description

This use case describes top-level navigation actions by different user types. As much as possible, the lower-level functionality is carried over from WordPress, BuddyPress and/or BuddyBoss. Customized behaviors are described in other use cases as explained below.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
  * [**S-1. Navigate as a non-member**](#s-1-navigate-as-a-non-member)
  * [**S-2. Navigate as a pre-member**](#s-2-navigate-as-a-pre-member)
  * [**S-3. Navigate as a member**](#s-3-navigate-as-a-member)
* [**Alternative Flows**](#alternative-flows)  
  
---

## Precondition 

None. Navigation is available to any user.

## Main Flow

* <a name="3.1"></a>`3.1` <sup>`implemented:` [ASSS-149](https://alphasss.atlassian.net/browse/ASSS-149), [ASSS-150](https://alphasss.atlassian.net/browse/ASSS-150)</sup> 
This use case begins when a user visits the site and begins interacting with it. This use case is perpetual; it ends only when the user (non-member, pre-member or member) leaves the site by closing the browser tab or by redirecting it to a different website.  
The 3 different user types may use the site with different access privileges and available functionalities. See the subflows below:

  1. Navigate as a non-member, which is exactly the same as a logged-out member, see *[(S-1)](#s-1-navigate-as-a-non-member)*.
  1. Navigate as a pre-member, see *[(S-2)](#s-2-navigate-as-a-pre-member)*.
  1. Navigate as a member, see *[(S-3)](#s-3-navigate-as-a-member)*.

## Subflows

### S-1. Navigate as a non-member

* <a name="3.6"></a>`3.6` <sup>`implemented:` [ASSS-151](https://alphasss.atlassian.net/browse/ASSS-151), [ASSS-152](https://alphasss.atlassian.net/browse/ASSS-152)</sup> 
The five elements available to non-member are listed and shown below. Note that these five elements might not be available in the same navigation structure to logged-in pre-members or members. See the mockup below.

  1. Home *[(3.5)](#3.5)*  
  1. Browse *[(3.4)](#3.4)*
  1. Blog *[(3.15)](#3.15)*
  1. Forum *[(3.16)](#3.16)*
  1. Register *[(3.2)](#3.2)*
  1. Login *[(3.3)](#3.3)*

<a href="images/UC3-Navigate-Non-Member.png" target="_blank"><img src="images/UC3-Navigate-Non-Member.png" alt="Use Case 3, Non-member main navigation elements" height="187" width="640" /></a><br>
**An example mockup of top-level navigation elements accessible to non-members.** <a href="images/UC3-Navigate-Non-Member.png" target="_blank">(Zoom)</a>

* <a name="3.2"></a>`3.2` <sup>`implemented:` [ASSS-153](https://alphasss.atlassian.net/browse/ASSS-153), [ASSS-154](https://alphasss.atlassian.net/browse/ASSS-154)</sup> 
A non-member can start a new member registration by clicking or tapping on the "Register" link on the main menu or the link/button in the top right corner of the screen. The registration functionality is further described in *[Use Case 2 – Register, Main Flow](UC2-Register#main-flow)*.

* <a name="3.3"></a>`3.3` <sup>`implemented:` [ASSS-155](https://alphasss.atlassian.net/browse/ASSS-155), [ASSS-156](https://alphasss.atlassian.net/browse/ASSS-156)</sup> 
An existing logged-out *member* is treated by the system as a *non-member*. She can login to the system by clicking or tapping on the "Login" link on the main menu or the link/button in the top right corner of the screen. The functionality is further described in *[Use Case 4 – Log In/Out, Main Flow](UC4-Log-In-Out#main-flow)*.

* <a name="3.8"></a>`3.8` <sup>`implemented:` [ASSS-157](https://alphasss.atlassian.net/browse/ASSS-157), [ASSS-158](https://alphasss.atlassian.net/browse/ASSS-158)</sup> 
An existing logged-out *pre-member* is treated by the system as a *non-member*. He can login to the system by clicking or tapping on the "Login" link on the main menu or the link/button in the top right corner of the screen. The functionality is further described in *[Use Case 4 – Log In/Out, Subflow S-2. Pre-member logs in](UC4-Log-In-Out#s-2-pre-member-logs-in)*. 

* <a name="3.4"></a>`3.4` <sup>`implemented:` [ASSS-159](https://alphasss.atlassian.net/browse/ASSS-159), [ASSS-160](https://alphasss.atlassian.net/browse/ASSS-160)</sup> 
A non-member can browse the member listings by clicking or tapping on the "Browse" element in the main menu. The functionality is further described in *[Use Case 14 – Browse Listing](UC14-Browse-Listing)*.

* <a name="3.5"></a>`3.5` <sup>`implemented:` [ASSS-161](https://alphasss.atlassian.net/browse/ASSS-161), [ASSS-162](https://alphasss.atlassian.net/browse/ASSS-162)</sup> 
A non-member can navigate to home page by clicking or tapping on the "Home" element in the main menu or by clicking/ tapping on the website logo area. The functionality is further described in *[Use Case 16 – Present Home](UC16-Present-Home)*.

* <a name="3.15"></a>`3.15` <sup>`implemented:` [ASSS-227](https://alphasss.atlassian.net/browse/ASSS-227), [ASSS-228](https://alphasss.atlassian.net/browse/ASSS-228)</sup> 
A non-member can navigate to the blog top-level screen by clicking on the "Blog" element in the main menu. The functionality is further described in *[Use Case 7 – Blog](UC7-Blog)*.

* <a name="3.16"></a>`3.16` <sup>`implemented:` [ASSS-229](https://alphasss.atlassian.net/browse/ASSS-229), [ASSS-230](https://alphasss.atlassian.net/browse/ASSS-230)</sup> 
A non-member can navigate to the forum top-level screen by clicking on the "Forum" element in the main menu. The functionality is further described in *[Use Case 8 – Forum](UC8-Forum)*.

* <a name="3.7"></a>`3.7` <sup>`implemented:` [ASSS-163](https://alphasss.atlassian.net/browse/ASSS-163), [ASSS-164](https://alphasss.atlassian.net/browse/ASSS-164)</sup> 
The default WordPress top bar navigation must never be displayed to non-members, or to logged-out members. Note that this is a default WP behavior, and this requirement is added here only for emphasis and clarification.

### S-2. Navigate as a pre-member

* <a name="3.18"></a>`3.18` <sup>`implemented:` [ASSS-233](https://alphasss.atlassian.net/browse/ASSS-233), [ASSS-234](https://alphasss.atlassian.net/browse/ASSS-234)</sup> 
The top-level navigation elements for pre-member shall be the same as the non-member's navigation *[(S-1)](#s-1-navigate-as-a-non-member)* with the following exception. The "Login" navigation elements must *not* appear to the pre-member anywhere within the website (see the example mockup below).

* <a name="3.9"></a>`3.9` <sup>`implemented:` [ASSS-165](https://alphasss.atlassian.net/browse/ASSS-165), [ASSS-166](https://alphasss.atlassian.net/browse/ASSS-166)</sup> 
The default WordPress (WP) top-bar navigation menu shall appear for pre-member. The pre-member's chosen nickname and a default silhouette (TODO: prepare a default image artwork) or miniature profile image shall be displayed in the right corner of WP top bar navigation at all times when the pre-member is logged in to the system. Note that this is a default WP behavior. See the example mockup below.

* <a name="3.10"></a>`3.10` <sup>`implemented:` [ASSS-167](https://alphasss.atlassian.net/browse/ASSS-167), [ASSS-168](https://alphasss.atlassian.net/browse/ASSS-168)</sup> 
When the pre-member hovers over the WP top-bar nickname or image area, a menu will expand (a default WP/ BuddyPress behavior). However, only the following 3 navigation choices shall be available to the pre-member from the expanded menu (see the example mockup below): 
  * "Edit My Profile"
  * "Register"
  * "Log Out"

<a href="images/UC3-Navigate-Pre-Member-WP-Menu.png" target="_blank"><img src="images/UC3-Navigate-Pre-Member-WP-Menu.png" alt="Use Case 3, Pre-member WP limited top bar navigation" height="187" width="640" /></a><br>
**An example mockup of pre-member WP top bar limited navigation menu.** <a href="images/UC3-Navigate-Pre-Member-WP-Menu.png" target="_blank">(Zoom)</a>

* <a name="3.21"></a>`3.21` <sup>`implemented:` [ASSS-254](https://alphasss.atlassian.net/browse/ASSS-254), [ASSS-255](https://alphasss.atlassian.net/browse/ASSS-255)</sup> 
As the pre-member navigates through the pages, for any new URI, an inserted message should appear at the top of the page below the main navigation menu, containing *links* to the following 2 screens:
  * final step of the registration flow with the invitation code submission, see *[Use Case 2 – Register, Subflow S-1. Pre-member submits invitation code at a later time](UC2-Register#s-1-pre-member-submits-invitation-code-at-a-later-time)*,
  * browse member listing pages, see *[Use Case 14 – Browse Listing](UC14-Browse-Listing)*.  
See the mockup example below.

* <a name="3.23"></a>`3.23` <sup>`implemented:` [ASSS-258](https://alphasss.atlassian.net/browse/ASSS-258), [ASSS-259](https://alphasss.atlassian.net/browse/ASSS-259)</sup> 
The message specified in *[(3.21)](#3.21)* can be closed by the pre-member clicking on the [X] button in the top-right corner of the message box. See the mockup below. However, as specified in *[(3.21)](#3.21)*, the message will be redisplayed for any new URI change with the exception of those specified in *[(3.22)](#3.22)*.

<a href="images/UC3-Navigate-Pre-Member-Message-Register-Reminder.png" target="_blank"><img src="images/UC3-Navigate-Pre-Member-Message-Register-Reminder.png" alt="Use Case 3, Pre-member Reminder to Complete the Registration and Submit the Invitation Code." height="313" width="640" /></a><br>
**An example mockup of pre-member reminder to complete the final registration step.** <a href="images/UC3-Navigate-Pre-Member-Message-Register-Reminder.png" target="_blank">(Zoom)</a>

* <a name="3.22"></a>`3.22` <sup>`implemented:` [ASSS-256](https://alphasss.atlassian.net/browse/ASSS-256), [ASSS-257](https://alphasss.atlassian.net/browse/ASSS-257)</sup> 
As the pre-member navigates through pages, the message specified in *[(3.21)](3.21)* should *not* appear on the following *pages*:
  * final step of the registration flow with the invitation code submission, see *[Use Case 2 – Register, Main Flow – 2.1](UC2-Register#2.1)*,
  * log in/out page, see *[Use Case 4 – Log In/Out, Main Flow – 4.6](UC4-Log-In-Out#4.6)*.

* <a name="3.24"></a>`3.24` <sup>`implemented:` [ASSS-260](https://alphasss.atlassian.net/browse/ASSS-260), [ASSS-261](https://alphasss.atlassian.net/browse/ASSS-261)</sup> 
Of course, the message must never be displayed again after the pre-member completes the final registration step and is logged-in as a member.

* <a name="3.11"></a>`3.11` <sup>`implemented:` [ASSS-169](https://alphasss.atlassian.net/browse/ASSS-169), [ASSS-170](https://alphasss.atlassian.net/browse/ASSS-170)</sup> 
When the pre-member selects "Edit My Profile" from the WP top bar navigation, the *[Use Case 5 – Edit Profile](UC5-Edit-Profile)* begins.

* <a name="3.13"></a>`3.13` <sup>`implemented:` [ASSS-171](https://alphasss.atlassian.net/browse/ASSS-171), [ASSS-172](https://alphasss.atlassian.net/browse/ASSS-172)</sup> 
The default left-side BuddyPress/ BuddyBoss navigation menu must be removed and never shown to the pre-member anywhere within the website. See the example mockup below.

<a href="images/UC3-Navigate-Pre-Member-No-Left-Side-Menu.png" target="_blank"><img src="images/UC3-Navigate-Pre-Member-No-Left-Side-Menu.png" alt="Use Case 3, Pre-Member Has No Access to Left-Side Menu" height="481" width="640" /></a><br>
**An example mockup to illustrate pre-member has no access to BuddyPress left-side navigation menu.** <a href="images/UC3-Navigate-Pre-Member-No-Left-Side-Menu.png" target="_blank">(Zoom)</a>

* <a name="3.12"></a>`3.12` <sup>`implemented:` [ASSS-173](https://alphasss.atlassian.net/browse/ASSS-173)</sup> 
When the pre-member selects "Log Out" from the WP top bar navigation, the *[Use Case 4 – Log In/Out, Main Flow – 4.6](UC4-Log-In-Out#4.6)* is executed.

### S-3. Navigate as a member

* <a name="3.19"></a>`3.19` <sup>`implemented:` [ASSS-235](https://alphasss.atlassian.net/browse/ASSS-235), [ASSS-236](https://alphasss.atlassian.net/browse/ASSS-236)</sup> 
The member top-level navigation shall be identical to the pre-member's navigation with the exceptions specified below in *[(3.14)](#3.14)* and *[(3.20)](#3.20)*. See the example mockup below.

* <a name="3.14"></a>`3.14` <sup>`implemented:` [ASSS-174](https://alphasss.atlassian.net/browse/ASSS-174), [ASSS-175](https://alphasss.atlassian.net/browse/ASSS-175)</sup> 
Following a successful log-in action, see the *[Use Case 4 – Log In/Out, Main Flow – 4.3](UC-Log-In-Out#4.3)*, the member is able to navigate all the following default BuddyPress/ BuddyBoss default top bar menu selections *plus* the "Invitations" element (see the example mockup below):

  * "Wall," default behavior
  * "Edit My Profile," see *[Use Case 5, Edit Profile](UC5-Edit-Profile)*
  * "Notifications," default behavior
  * "Connections," default behavior ("Friends" label renamed)
  * "Teams," see *[Use Case 17, Teams](UC17-Teams)*
  * "Forums," see *[Use Case 8, Forum](UC8-Forum)*
  * "Photos," default behavior
  * "Settings," see *[Use Case 18, User Settings](UC18-User-Settings)*
  * "Invitations," see *[Use Case 1, Invite Someone, Subflow S-1. Send invitation code via an external message](UC1-Invite-Someone#s-1-send-invitation-code-via-an-external-message)*

* <a name="3.20"></a>`3.20` <sup>`implemented:` [ASSS-237](https://alphasss.atlassian.net/browse/ASSS-237), [ASSS-238](https://alphasss.atlassian.net/browse/ASSS-238)</sup> 
The default left-side BuddyPress/ BuddyBoss navigation menu must be presented to the member (default BP/ BB behavior). See the example mockup below.

<a href="images/UC3-Navigate-Member.png" target="_blank"><img src="images/UC3-Navigate-Member.png" alt="Use Case 3, Member navigation menus" height="375" width="640" /></a><br>
**An example mockup of member navigation menus.** <a href="images/UC3-Navigate-Member.png" target="_blank">(Zoom)</a>

## Alternative Flows

None.