# Flow of Events for *Invite Someone* Use Case 1

## Brief Description

This use case provides a mechanism for a member (or pilot, or admin) to invite any non-member to join and become a member. TODO – expand a bit more, and explain its temporary nature.
## Preconditions

* <a name="1.1"></a>`1.1` Only an existing and current (TODO, explain "current") member can invite a non-member to join the club. Therefore, for this use case to begin, the *Register Use Case 2* must have completed successfully.

## Main Flow

* <a name="1.2"></a>`1.2` The use case begins when a member navigates to the "Invitations" tab on his/her profile and generates a new invitation code (TODO, reference to UI example 1).

* <a name="1.3"></a>`1.3` The member delivers the code, by email or by any other means, to the non-member. The use case ends.

## Subflows

None.

## Alternative Flows

None.

## Additional System Requirements

* <a name="1.4"></a>`1.4` Invitation code strings should be as simple as possible. (A high-level of security is *not* a requirement in this case).
* Length: 4-characters long.
* Random combination of characters: 0-9, A-Z
* The UI should display any letters in the codes as capitals. (Case-insensitive on validation, TODO – reference to Registration use case.)
* <a name="1.5"></a>`1.5` A member can generate one code at a time for each click on a button. There are no restrictions on how many codes can a member generate in any single session. However, there will be no bulk generation functionality, whereas a set of multiple invitation codes are generated with each single click.
* <a name="1.6"></a>`1.6` Each invitation code shall be unique. If it is generated and displayed to the member once, it must be invalidated and never used again for this, or for any other, member.
* <a name="1.7"></a>`1.7` In the future, after the large number of available unique codes have been exhausted, the length of the invitation code strings can increase to 5. (Approximately 1.7 million 4-character-long invitation codes. TODO link)
* <a name="1.8"></a>`1.8` Any existing invitation code must be invalidated (see 1.6, above) after it has been used to successfully register a new member.
* <a name="1.9"></a>`1.9` Any existing invitation code must be invalidated (see 1.6, above) if it has not been used to register a new member within 24 hours from the time of its generation. Note the time should be calibratable (we might adjust it in the future). Therefore, please do not hard-code the numeric value in the code. Use a constant.
* <a name="1.10"></a>`1.10` In the persistent storage (database), the system should store the relationships of which member invited which member. This information will be very important for the future *Use Case 11 - Points Accumulation* (TODO link to the use case). (TODO, no encryption, what other information to store?)
* <a name="1.11"></a>`1.11` From the UI point of view, the invitation functionality should be implemented as a new page accessible from the left-menu navigation element on the Member page titled "Invitations". (TODO – create a mockup).

##Notes

The following is based on my quick research. *These are not requirements, just semi-random notes.*
The information might be useful for some additional background while brainstorming, designing and implementing this use case.
1. [Easy Invitation Codes]( https://wordpress.org/plugins/baw-invitation-codes/) plugin. It is no longer maintained by the developer. Therefore, it should not be relied upon for the purpose of our project. However, the code might be useful to help expand or brainstorm on the ideas contained within.
1. [CM Invitation codes]( https://www.cminds.com/cmdownloads/cm-invitation-codes/) I know nothing about this site or its author. It could be useful and fantastic, or it could be nothing, or it could be dangerous. Better exercise caution when downloading.
1. [Viral Invites]( http://pluginferno.com/products/viral-invites/) Looks quite interesting. The plugin is not free, but we can purchase it if there it might be useful for us. If it is useless, then the [refund policy]( http://pluginferno.com/about/) is perfectly fine.
1. [Invitation codes combinations number](http://math.stackexchange.com/questions/605450/using-the-english-alphabet-a-z-and-digits-0-9-how-many-combinations-are-possibl). The the lazy ones (like me), here's the math how to calculate the number of unique invitation codes.
1. [Example of tabular UI at 1:15]( https://www.youtube.com/watch?v=u6_zl1nj3cs) The plugin Pie Register is not much useful for us for the purpose of this use case. But they are using invitation codes, and the UI presentation looks good – for inspiration.
