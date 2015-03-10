
# Flow of Events for *User Settings* Use Case 18

## Brief Description

Once again, this use case attempts, as much as possible, to carry over the functionality of BuddyPress/ BuddyBoss. And some functionalities are removed and simplified as they do not coincide with our vision.
  
---
### Contents
* [**Preconditions**](#preconditions)
* [**Main Flow**](#main-flow)
* [**Subflows**](#subflows)
* [**Alternative Flows**](#alternative-flows)  
  
---

## Preconditions

* <a name="18.1"></a>`18.1` <sup>`planned:` [ASSS-288](https://alphasss.atlassian.net/browse/ASSS-288), [ASSS-289](https://alphasss.atlassian.net/browse/ASSS-289)</sup> 
Only a logged-in member can start this use case. Neither non-members nor pre-members have access to the "Settings" area, see *[Use Case 3 – Navigate, S-2. Navigate as a pre-member – 3.13](UC3-Navigate#3.13)*.

## Main Flow

* <a name="18.4"></a>`18.4` <sup>`planned:` [ASSS-290](https://alphasss.atlassian.net/browse/ASSS-290), [ASSS-291](https://alphasss.atlassian.net/browse/ASSS-291)</sup> 
There shall be only 1 tab in the member settings area:
  * Password, see *[(18.2)](#18.2)*.

* <a name="18.2"></a>`18.2` <sup>`planned:` [ASSS-292](https://alphasss.atlassian.net/browse/ASSS-292), [ASSS-293](https://alphasss.atlassian.net/browse/ASSS-293)</sup> 
The first tab within the "Settings" area shall contain only the "Change Password" form. The form consists of 2 password input fields and the "strength indicator", which is just like the first step of the registration flow, see *[Use Case 2 – Register, Main Flow](UC2-Register#main-flow)* and see the mockup example below.

<a href="images/UC18-Settings-Change-Password.png" target="_blank"><img src="images/UC18-Settings-Change-Password.png" alt="Use Case 18, Settings – Change Password form." height="480" width="640" /></a><br> 
**An example mockup illustrating the settings password change form.** 
<a href="images/UC18-Settings-Change-Password.png" target="_blank">(Zoom)</a>

* <a name="18.3"></a>`18.3` <sup>`planned:` [ASSS-294](https://alphasss.atlassian.net/browse/ASSS-294), [ASSS-295](https://alphasss.atlassian.net/browse/ASSS-295)</sup> 
The "Change Password" form shall follow the same validation rules as specified in the *[Use Case 2 – Alternate Flow E-3. Password validation fails](UC2-Register#e-3-password-validation-fails)*.

* <a name="18.5"></a>`18.5` <sup>`planned:` [ASSS-296](https://alphasss.atlassian.net/browse/ASSS-296), [ASSS-297](https://alphasss.atlassian.net/browse/ASSS-297)</sup> 
The following tab areas should be removed and made inaccessible to the members or pre-members:
  * "Email" is not being collected. Therefore, the tab and the input field should not be available.
  * "Profile Visibility" tab should not be available. All the information that members or pre-members provide should be made public and always visible to everyone.

## Subflows

None.

## Alternative Flows

None.

## Notes

1. For visual consistency and time-to-market expediency, it is *recommended* that GravityForms should be used to implement this use case. However, if impractical or time-consuming, it is fine to use another suitable approach
