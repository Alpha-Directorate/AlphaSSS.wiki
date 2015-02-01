# Flow of Events for *Invite Someone* Use Case 1

## Brief Description

The only way for a non-member to join AlphaSSS is by invitation. This use case provides a mechanism for a member to invite any non-member to join the social space and become a member.

## Preconditions

* <a name="1.1"></a>`1.1` Only a logged-in member can invite a non-member to join AlphaSSS. Therefore, for this use case to begin, the main flow of the *[Use Case 4 - Register]()<sup>TODO: create</sup>* must have completed successfully.

## Main Flow

* <a name="1.12"></a>`1.12` This use case begins through one of the two distinct scenarios described below:

  1. Send the invitation code automatically, in "real-time", in response to a request from the non-member who is using the system at the same time as the member is. This scenario is described here in the Main Flow.

  1. Generate the invitation code manually and deliver it through some external method of communication (e.g. SMS, email, telephone call, Facebook, Twitter etc.) to a non-member. This scenario is described in the *[Subflow S-1](#s-1-send-invitation-code-via-an-external-message)* below.

* <a name="1.17"></a>`1.17` In the first scenario, if the invitation request is triggered in "real-time" by a non-member who presses the "Request Invitation" button (see also *[UC12 - Request Invitation](UC12-Request-Invitation#main-flow)*), then the system shall generate the invitation code automatically with no additional actions required of the member. See the example mockup below. See also *[System Requirements - Invitation Code Generation Rules](#invitation-code-generation-rules)* below.


