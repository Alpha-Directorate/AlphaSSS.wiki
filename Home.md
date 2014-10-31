# Use Case Diagram with Summaries

<a href="https://raw.githubusercontent.com/alpha-social-club/alpha-social-development/master/images/Alpha-Social-Club-Use-Case-Diagram-Phase-1.png" target="_blank"><img src="https://raw.githubusercontent.com/alpha-social-club/alpha-social-development/master/images/Alpha-Social-Club-Use-Case-Diagram-Phase-1.png" alt="Alfa Social Club Phase 1 - Use Case Diagram"></a>

## Use Case 1 -- *Invite Someone*

In this case, we use invitation codes. Admin must manually assign a code that is tracked by the system. This is not ideal. Most user-friendly solution would be to extend [Invite Anyone]( https://wordpress.org/plugins/invite-anyone/) plugin. Also see the issue [#2](https://github.com/alpha-social-club/alpha-social-development/issues/2).

## Use Case 2 -- *Register*

This use case has been designed using the [Gravity Forms](http://www.gravityforms.com/) plugin with their [User Registration](http://www.gravityforms.com/add-ons/user-registration/) add-on, and integrated with [BuddyPress](https://buddypress.org/). In the near future, we will need to customize it with separate registration flows for Teachers vs. Students.

## Use Case 3 -- *Browse Listings*

This use case is satisfied using the off-the-shelf functionality of BuddyPress. In the future, it should be extended with additional features -- especially clever sorting of member listings. But in the beginning, it's not necessary.

## Use Case 4 -- *Log In/Out*

This functionality is kindly provided by the BuddyPress/WordPress combo. It would be cool to customize the appearance of the login form though. Perhaps there is a plugin... I haven't looked for it yet.

## Use Case 5 -- *Edit Profile*

This is provided by Gravity Forms and BuddyPress. However, need to verify that GF and BP play nicely together. In the future, different forms will be required for editing Teacher/Student profiles. See Use Case 2.

## Use Case 6 -- *Search*

This use case is only relevant to searching member profiles. Many great plugins are available, and can be further extended if needed. Currently, using [BP Profile Search](https://wordpress.org/plugins/bp-profile-search/). Related to this UC, see Use Case 3.

## Use Case 7 -- *Comment in Blog*

Oh... this is just the plain vanilla, out-of-the-box functionality which existed in WordPress since its very inception. Long live [Matt Mullenweg](http://ma.tt/), the super-stud and my hero!

## Use Case 8 -- *Participate in Forum*

The forum functionality is provided by [bbPress](https://bbpress.org/). There is one general forum, and every Teacher owns his/her private group thanks to [bbP Private Groups](https://wordpress.org/plugins/bbp-private-groups/) plugin. And private forum groups are related to UC 9 below.

## [Use Case 9 -- *Private Group Chat*](https://github.com/alpha-social-club/alpha-social-development/wiki/Chat)

This use case allows a teacher to chat with students in a private group (classroom). The chat exists only on the classroom pages. It must not exist on any other pages. The chat is active only when the teacher is online.