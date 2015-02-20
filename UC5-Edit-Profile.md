# Flow of Events for *Edit Profile* Use Case 5

## Brief Description

This use case describes all the customized behaviors, which are specifically related to the profile editing and viewing. Members *and* pre-members have full access to the functionality described in this use case.

## Definitions

* *A __pre-member__ is a user who has partially completed registration by submitting his nickname and password. However he has not provided a valid invitation code yet; therefore, his registration is incomplete.*  
  
* *A __non-member__ is a user who has never previously registered or who is a registered user, but is presently logged out.*

## Preconditions

The pre-member or member must have successfully logged in, before this use case can begin. See *[Use Case 4, Log In/Out, Main Flow – 4.3](UC4-Log-In-Out#4.3)*.

## Main Flow

* <a name="5.1"></a>`5.1` The use case is started by a pre-member or member (further referred to as "user") clicking/tapping on the "Profile" left-side navigation menu element. Upon this action, the user shall be always redirected to the "View" tab in the Profile section. See the example mockup below.

* <a name="5.2"></a>`5.2` Only the following fields are made viewable to everyone by default.
  * "Nickname." By default, the value is set to the Nickname the user has chosen during the first step of the registration flow. See *[Use Case 2, Register, Main Flow](UC2-Register#main-flow)*. Non-editable.
  * "Display Name." By default, the value is set to be identical to Nickname. Editable.
  * "About." By default, the value is empty. Editable.
There are no other user profile values. (This is for our first public release. In the future, we will be adding more.) See the example mockup below.

* <a name="5.4"></a>`5.4` By default, the profile image shall be a default silhouette (TODO: prepare an image artwork). The image is editable through the default Change Profile Photo UI. Also, the same image, but appropriately resized, must be displayed in the right corner of the WordPress top-bar navigation. See the example mockup below. (Note: this requirement 5.4 is just the default WordPress behavior, so no work is expected. However, I believe the clarification is important.)

* <a name="5.3"></a>`5.3` Profile User Interface (UI) shall have tooltips that present useful explanatory information on cursor hover events. The question mark should be a graphic icon (TODO: prepare an image artwork). See the example mockup below. Note: for basic reference on tooltips, please see [Wikipedia article]( http://en.wikipedia.org/wiki/Tooltip) and [jQuery docs](http://jqueryui.com/tooltip/).

<a href="images/UC5-Edit-Profile-View.png" target="_blank"><img src="images/UC5-Edit-Profile-View.png" alt="Use Case 5, Default Profile View Area" /></a><br>
**An example mockup of default profile view.** <a href="images/UC5-Edit-Profile-View.png" target="_blank">(Zoom)</a>

* <a name="5.5"></a>`5.5` Upon clicking/ tapping on the default "Edit" tab, the following information shall be displayed (see also the example mockup below):
  * Nickname. This field is for display only and it is non-editable. The nickname is created when the non-member status changes to pre-member; see *[Use Case 2, Register, Main Flow – 2.29](UC2-Register#2.29)*. (Note: that AlphaSSS "nickname" is equivalent to WP "username", which is also non-editable; therefore no customization is needed here.)
  * Display Name. See TODO below.
  * About. See TODO below.

* <a name="5.6"></a>`5.6` On the "Edit" profile area, the following UI elements shall be modified from the BuddyPress/ BuddyBoss defaults:
  * Remove the default heading: "Editing 'Required Info' Profile Group
  * Remove the 2 default buttons "Required Info" and "Optional Info".
  * All the profile information should be visually grouped together within the "Edit" area with the headers "Non-Editable Info" and "Optional, Editable Info" (see also the example mockup below).
