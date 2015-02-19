# Flow of Events for *Navigate* Use Case 3

## Brief Description

As much as possible, the functionality is carried over from WordPress, BuddyPress and/or BuddyBoss. Any AlphaSSS-specific, customized behavior is described in this use case.

## Definitions

* *A __pre-member__ is a user who has partially completed registration  by submitting his nickname and password. However he has not provided a valid invitation code yet; therefore, his registration is incomplete.*  
  
* *A __non-member__ is a user who has never previously registered or who is a registered user, but is presently logged out.*

## Precondition 

None.

## Main Flow

* <a name="3.1"></a>`3.1` This use case begins when any type of user visits the site and begins interacting with it. This use case is persistent; it ends only when a user (non-member, pre-member or member) leaves the site by closing the browser tab or by pointing it to a different site.  
The 3 different user types may use the site with different access privileges and available functionalities:

  1. Navigate as a non-member, which is exactly the same as a logged-out member, see *[(S-1)](#s-1-navigate-as-a-non-member)*.
  1. Navigate as a pre-member, see *[(S-2)](#s-2-navigate-as-a-pre-member)*.
  1. Navigate as a member, see *[(S-3)](#s-3-navigate-as-a-member)*.

## Subflows

### S-1. Navigate as a non-member

* <a name="3.6"></a>`3.6` The four elements available to non-member are listed and shown below. These four navigation elements are only available when the user is navigating as a non-member (same as a logged-out member). They are not available in the same navigation layout to pre-members or members.

  1. Register *[(3.2)](#3.2)*
  1. Login *[(3.3)](#3.3)*
  1. Browse *[(3.4)](#3.4)*
  1. Home *[(3.5)](#3.5)*  
See the mockup below.

<a href="images/UC3-Navigate-Non-Member.png" target="_blank"><img src="images/UC3-Navigate-Non-Member.png" alt="Use Case 3, Non-member main navigation elements" /></a><br>
**An example mockup of non-member main navigation elements on any page.** <a href="images/UC3-Navigate-Non-Member.png" target="_blank">(Zoom)</a>

* <a name="3.2"></a>`3.2` A non-member can start a new member registration by clicking or tapping on the "Register" link or button. The registration functionality is further described in *[Use Case 2 – Register, Main Flow](UC2-Register#main-flow)*.

* <a name="3.3"></a>`3.3` An existing member, who is currently logged out and therefore using the system as a non-member, can login to the system by clicking or tapping on the "Login" link or button. The member login functionality is described in *[Use Case 4 – Log In/Out, Main Flow](UC4-Log-In-Out#main-flow)*.

* <a name="3.8"></a>`3.8` An existing pre-member, who is currently logged out and therefore using the system as a non-member, can login to the system by clicking or tapping on the "Login" link or button. The member login functionality is described in *[Use Case 4 – Log In/Out, Subflow S-2. Pre-member logs in](UC4-Log-In-Out#s-2-pre-member-logs-in)*. 

* <a name="3.4"></a>`3.4` Any non-member can browse the member listings by clicking or tapping on the "Browse" link or button. This functionality is described in the Subflow *[(S-4)](#s-4-browse-member-listing)* below.

* <a name="3.5"></a>`3.5` Non-member can navigate to home page by clicking or tapping on the "Home" link or button, or on the logo. This functionality is described in the Subflow *[(S-5)](#s-5-navigate-home-page)* below.

* <a name="3.7"></a>`3.7` The default WordPress top bar navigation must never be displayed to non-members (or logged-out members).

### S-2. Navigate as a pre-member

* <a name="3.9"></a>`3.9` The pre-member has access to the default WordPress (WP) top-bar navigation menu. The pre-member's chosen nickname and a default silhouette or miniature profile image, avatar (TODO: prepare a default image artwork) shall be displayed in the top right corner at all time when the pre-member is logged in to the system. See the example mockup below.

* <a name="3.10"></a>`3.10` When the pre-member hovers over the WP top-bar nickname or image area, a menu will expand (default WP behavior). Only the following two navigation options shall be available to pre-member: (1) "Edit My Profile" and (2) "Log Out". See the mockup example below.

<a href="images/UC3-Navigate-Non-Member-WP-Menu.png" target="_blank"><img src="images/UC3-Navigate-Non-Member-WP-Menu.png" alt="Use Case 3, Non-member WP limited top bar navigation" /></a><br>
**An example mockup of non-member WP top bar limited navigation menu.** <a href="images/UC3-Navigate-Non-Member-WP-Menu.png" target="_blank">(Zoom)</a>

* <a name="3.11"></a>`3.11` When the pre-member selects "Edit My Profile", the *[Use Case 5 – Edit Profile](UC5-Edit-Profile)* begins.

* <a name="3.13"></a>`3.13` The left-side BuddyPress/BuddyBoss navigation must never be shown to pre-members. See the example mockup below.

<a href="images/UC3-Navigate-Non-Member-No-Left-Side-Menu.png" target="_blank"><img src="images/UC3-Navigate-Non-Member-No-Left-Side-Menu.png" alt="Use Case 3, Non-member No Access to Left-Side Menu" /></a><br>
**An example mockup to illustrate non-member has no access to BuddyPress left-side navigation menu.** <a href="images/UC3-Navigate-Non-Member-No-Left-Side-Menu.png" target="_blank">(Zoom)</a>

* <a name="3.12"></a>`3.12` When the pre-member selects "Log Out", the *[Use Case 4 – Log In/Out, Main Flow – 4.6](UC4-Log-In-Out#4.6)* is executed.

### S-3. Navigate as a member

* <a name="3.14"></a>`3.14` Following successful log-in action, see the *[Use Case 4 – Log In/Out, Main Flow – 4.3](UC-Log-In-Out#4.3)*, the member is able to navigate all the default BuddyPress/ BuddyBoss menu selections with a few extras, as follows:

  * Wall, default behavior
  * Profile, see *[Use Case 5, Edit Profile](UC5-Edit-Profile)*
  * Notifications, default behavior
  * Friends, default behavior
  * Groups (TODO: some customization)
  * Forums (TODO: some customization)
  * Photos, default behavior
  * Settings, default behavior
  * Invitations, see *[Use Case 1, Invite Someone, Subflow S-1. Send invitation code via an external message](UC1-Invite-Someone#s-1-send-invitation-code-via-an-external-message)*

### S-4. Browse member listing

TODO: Need to analyze and elaborate.

### S-5. Navigate home page

TODO: Need to analyze and elaborate.

## Alternative Flows

None.