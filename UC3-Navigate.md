# Flow of Events for *Navigate* Use Case 3

## Brief Description

As much as possible, the functionality is carried over from WordPress, BuddyPress and/or BuddyBoss. Any AlphaSSS-specific, customized behavior is described in this use case.

## Precondition

None.

## Main Flow

* <a name="3.1"></a>`3.1` This use case begins when any type of user visits the site and begins interacting with it. The use case ends when the user: non-member, pre-member or member abandons the site by closing the browser tab or pointing it to a different site.  
There are 3 different user types that may use the site with different access privileges and functionalities:

  1. Navigate as a non-member, which is exactly the same as a logged-out member, see *[(S-1)](#s-1-navigate-as-a-non-member)*.
  1. Navigate as a pre-member, see *[(S-2)](#s-2-navigate-as-a-pre-member)*.
  1. Navigate as a member, see *[(S-3)](#s-3-navigate-as-a-member)*.

## Subflows

### S-1. Navigate as a non-member

* <a name="3.6"></a>`3.6` Navigation elements available to non-member are:

  1. Register *[(3.2)](#3.2)*
  1. Login *[(3.3)](#3.3)*
  1. Browse *[(3.4)](#3.4)*
  1. Home *[(3.5)](#3.5)*  
See the mockup below.

<a href="images/UC3-Navigate-Non-Member.png" target="_blank"><img src="images/UC3-Navigate-Non-Member.png" alt="Use Case 3, Non-member main navigation elements" /></a><br>
**An example mockup of non-member main navigation elements on any page.** <a href="images/UC3-Navigate-Non-Member.png" target="_blank">(Zoom)</a>

* <a name="3.2"></a>`3.2` Non-member can start a new member registration by clicking or tapping on the "Register" link or button. The registration functionality is described in *[Use Case 2 – Register](UC2-Register)*.

* <a name="3.3"></a>`3.3` Non-member can login to the system by clicking or tapping on the "Login" link or button. The login functionality is described in *[Use Case 4 – Log In/Out](UC4-Log-In-Out)*.

* <a name="3.4"></a>`3.4` Non-member can browse the member listings by clicking or tapping on the "Browse" link or button. This functionality is described in the Subflow [S-4]() TODO below.

* <a name="3.5"></a>`3.5` Non-member can navigate to home page by clicking or tapping on the "Home" link or button, or on the logo. This functionality is described in the Subflow [S-5]() TODO below.

* <a name="3.7"></a>`3.7` The top bar WordPress navigation is never available to non-members.

### S-2. Navigate as a pre-member

### S-3. Navigate as a member

### S-4. Browse member listing

### S-5. Navigate home page

## Alternative Flows

None.
