# Summary

This use case allows any single teacher to chat with many students inside a chat room (classroom). The chat is displayed only on individual teacher classroom pages (i.e. private groups in BuddyPress), and on no other pages. There are no private (1-on-1) chat rooms anywhere on the site.

# Flow of Events for *Private Group Chat* Use Case

## Preconditions

A student must have previously joined the teacher's classroom. The teacher must be presently logged-in to the site for the chat to be open and available.

## Main Flow

1. The student starts this use case by clicking/tapping on a link leading to the teacher's classroom.

2. The student may participate in live online exchange of messages with other students and the teacher. This is a group chat. All messages are contained within this classroom chat room, and not visible to anybody else who is not inside the classroom.

3. The teacher acts as the administrator/moderator of the chat room that he/she owns. In addition of course, the site admin has the same privileges (capabilities) as the teacher.

4. When the teacher goes offline [*(S-1)*](Chat#s-1-the-teacher-goes-offline), the group chat terminates. The use case ends.

## Subflows
### *(S-1)* The teacher goes offline.

1. When the teacher goes offline (logs out of the site) at any time there are any students present inside the chat room, a message is immediately presented to the students that the teacher has left the room (e.g. AJAX popup).

2. The chat becomes non-responsive to any new inputs, and the student clicks the button (or closes the window). The use case ends.

## Alternative Flows
None.

## Additional System Requirements or Constraints

1. Within the AlphaSocial.Club (ASC) site, all the live chat rooms must be non-overlapping. In other words, any one member (teacher or student) can exist in one and only one room at any point of time.