# Summary

This use case allows any single teacher to chat with many students inside the chat room (classroom). The chat is used only on individual teacher classroom pages (i.e. private groups in BuddyPress), and on no other pages. There are no private (1-on-1) chat rooms anywhere on the site.

# Flow of Events for *Chat* Use Case

## Preconditions

A student must previously join the teacher's classroom. The teacher must be currently logged-in to the site for the chat to be open and available.

## Main Flow

1. The student starts this use case by clicking/tapping on a link leading to the teacher's classroom.

2. The student may participate in live online exchange of messages with other students and the teacher. This is a group chat. All messages are contained within this classroom chat room and not visible to anybody else who does not belong to the classroom.

3. The teacher acts as the administrator of the chat in his/her own classroom chat room. Of course, the global website admin has the same privileges (capabilities) as the teacher.

4. When the teacher goes offline [*(S-1)*](Chat#s-1-teacher-logs-out), the group chat terminates. 

5. The Use Case ends.

## Subflows

### *(S-1)* Teacher Logs Out

## Alternative Flows
None.

## Additional System Requirements
None.