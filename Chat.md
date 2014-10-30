# Summary

This use case allows any single teacher to chat with many students inside a chat room (classroom). The chat is displayed only on individual teacher classroom pages (i.e. private groups in BuddyPress), and on no other pages. There are no private (1-on-1) chat rooms anywhere on the site.

# Flow of Events for *Private Group Chat* Use Case

## Preconditions

A student must have previously joined the teacher's classroom. The teacher must be presently logged-in to the site for the chat to be open and available.

## Main Flow

1. The student starts this use case by clicking/tapping on a link leading to the teacher's classroom [*(S-2)*](Chat#s-2-attempt-to-enter-classroom-when-the-teacher-is-offline).

2. The student may now participate in live online exchange of messages with other students and the teacher. This is a group chat. All messages are contained within this classroom chat, and not visible to anybody else who is not inside this classroom.

3. The teacher acts as the administrator/moderator of the chat room that he/she owns. In addition of course, the site admin has the same privileges (capabilities) as the teacher.

4. When the teacher goes offline [*(S-1)*](Chat#s-1-the-teacher-goes-offline), the group chat terminates. The use case ends.

## Subflows
### *(S-1)* The teacher goes offline.

1. When the teacher goes offline (logs out of the site) and there are any students present inside the chat room, a message (e.g. via AJAX popup) is immediately displayed to the students that the teacher has left the room and the chatroom is now closed.

2. The chat window becomes non-responsive to any new user inputs, and the student clicks the button (or closes the window). The use case ends.

### *(S-2)* Attempt to enter classroom when the teacher is offline.

1. Through some user interface mechanism, the system must disallow any member to enter the classroom if the teacher-owner of this classroom is offline. (Essentially, the door to this classroom is locked, therefore it cannot be entered.)

## Alternative Flows
None.

## Additional System Requirements and Constraints

1. Within the AlphaSocial.Club (ASC) site, all the live chat rooms must be non-overlapping. In other words, any one member (teacher or student) can exist in one and only one room at any point of time.

2. A teacher should be able to moderate his own chat room. But he should not be permitted to moderate any other chat rooms. The system must make any such actions impossible.

3. Any teacher "A" can enter any other teacher's "B" classroom. In this case, the teacher "A" assumes the role of the student in the classroom owned by the teacher "B". Note that the requirement 1. above (no overlaps) must always hold.

4. Students and the teacher inside a classroom can talk within the classroom only as a group. Nobody -- not even the teacher -- is allowed to open separate 1-to-1 or any other additional chat windows embedded within the main group classroom chat.

5. Site admin can enter any live chatroom. Note that the requirement (1) above (no overlaps) still holds.