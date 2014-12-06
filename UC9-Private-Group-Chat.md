# Flow of Events for *Private Group Chat* Use Case 9

## Preconditions

* <a name="9.1"></a>`9.1` A member must belong to the pilot's private group—further referred to as the pilot's *circle*—for this use case to begin. (*S-XXX*, member is not in the circle, redirection)

## Main Flow

* <a name="9.2"></a>`9.2` (TODO – this req. is flawed!) This use begins when the pilot is detected logged-in and online. When this happens, the chat UI (user interface) elements become available to other members.

* <a name="9.3"></a>`9.3` A member enters the pilot's lounge by clicking/tapping on a link or a button. (S-XXX, member is not in the circle, redirection)

* <a name="9.4"></a>`9.4` With members who are currently in the lounge chat, the members and the pilot may participate in real-time exchange of text messages. This is a group chat. 

* <a name="9.5"></a>`9.5` The pilot acts in the role of the administrator of the lounge chat, but only within his/her own circle.

* <a name="9.6"></a>`9.6` Naturally, the site administrator has the same role (capabilities) as the pilot for any circle and any lounge chat.

* <a name="9.7"></a>`9.7` When the pilot goes offline, the lounge chat terminates (S-XXX), and the Use Case ends.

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

3. Any teacher "A" can enter any other teacher's "B" classroom. In this case, the teacher "A" assumes the role of the student in the classroom owned by the teacher "B". Note that the requirement 1 above (no overlaps) must always hold.

4. Students and the teacher inside a classroom can talk within the classroom only as a group. Nobody -- not even the teacher -- is allowed to open separate 1-to-1 or any other additional chat windows embedded within the main group classroom chat.

5. Site admin can enter any live chatroom. Note that the requirement 1 above (no overlaps) still holds.