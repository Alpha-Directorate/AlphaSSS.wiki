# Flow of Events for *Request Invitation* Use Case 12

## Brief Description

The use case is typically started by a non-member. It allows him/her to request an invitation code in order to complete the registration. See also: [UC2-Register]() (Link TODO).

## Preconditions

This use case can be started by any user who is *not* currently logged in. In fact, since we do not have a rule *"one account per one person"*, any existing member can log out and go through this registration use case to create a new, separate account. See also: [UC4 - Log In/Out]() (TODO link).

## Main Flow

* <a name="12.1"></a>`12.1` The use case begins when a non-member navigates to the "Browse" page(s) and clicks on the button "Request invitation" [S-2](S-2) (TODO link). The "Request invitation" button appears only next to the members who are currently online (see the mockup below). Also, see [UC3 - Browse Listing]() (TODO link).

![Mockup for UC12-Request Invitation: Browse Member Listing to Request Invitation](images/UC12-Request-Invitation-Step-1.png)<br>
**An example mockup of non-member requesting invitation, first step.**

* <a name="12.2"></a>`12.2` On the same page (e.g. using AJAX technology), the system confirms that the invitation request has been delivered to the member (see the mockup below). (TODO - what about the cases of failed delivery requests.)

![Mockup for UC12-Request Invitation: Confirm That Invitation Has Been Sent](images/UC12-Request-Invitation-Confirmation.png)<br>
**An example mockup of the confirmation that request has been sent.**

* <a name="12.2"></a>`12.2` After the member clicks on the button to "Deliver the Code" (see [Use Case "Send Invitation"]() TODO link), the system displays to the non-member the newly generated invitation code with a link/button to complete the registration (see the mockup below).

![Mockup for UC12-Request Invitation: Code Has Been Delivered](images/UC12-Request-Invitation-Code-Delivered.png)<br>
**An example mockup of the newly generated invitation code.**

## Subflows

### S-1. Multiple "Request Invitation" buttons clicked? What then?

TODO

### S-2. Request invitation code by posting in the general forum.

TODO

## Alternative Flows

### E-1. Member, to whom request has been sent, is now offline.

TODO

## Additional System Requirements

## Notes

*This section does not introduce any more requirements, just a variety of notes and comments.* They might be useful as reminders, additional background, and for brainstorming, evolving and designing the use case.

1. **Presence detection (TODO).**<br>
