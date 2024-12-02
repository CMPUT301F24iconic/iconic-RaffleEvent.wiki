# Event

## Event
| **Responsibilities**                                                                                                                                         | **Collaborators**        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| Represents an event within the raffle system, storing event details such as title, description, location, date, time, and attendee lists                      |                          |
| Handles operations related to attendees, such as adding to or removing from waiting, registered, declined, or invited lists                                   |                          |
| Manages event properties such as geolocation requirements, maximum attendees, and waiting list limits                                                         |                          |
| Generates and retrieves event-related QR code and its URL                                                                                                     |                          |
| Tracks the organizer and facility IDs associated with the event                                                                                               |                          |
| Stores and retrieves locations where entrants joined the waiting list                                                                                        |                          |
| Initializes default values for key attributes like waiting list, registered attendees, and maximum attendees                                                  |                          |
| Provides utility methods to check limits on attendees and waiting lists                                                                                       |                          |

## EventController
| **Responsibilities**                                                                                                          | **Collaborators**         |
|------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Fetches, updates, and deletes event details                                                                                  | FirebaseAttendee        |
| Manages waiting lists: adding/removing users, setting limits, and validating constraints                                      | FirebaseStorage                |
| Handles operations related to QR codes, including validation, extraction of event IDs, and uploading                         | User        |
| Uploads media related to events, such as posters and QR codes                                                                |     Event    |
| Sends notifications about event-related updates, such as draw results                                                        | Notification           |
| Facilitates user actions like joining/leaving waiting lists, accepting/declining invitations, and fetching user-associated events |        Various `Callback` interfaces          |
| Provides callback interfaces to handle asynchronous operations and error responses                                           |  |

## AdminEventActivity
| **Responsibilities**                                                                                                                                                            | **Collaborators**         |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Displays a list of events fetched from Firebase.                                                                                                                                   | **FirebaseOrganizer**: Fetches and deletes events from Firebase. |
| Allows the admin to delete events after confirming the action through a dialog.                                                                                                  | **Event**: Represents the event to be deleted. |
| Handles the interaction with the ListView to show event titles and respond to item clicks.                                                                                         | **ArrayAdapter**: Binds event titles to the ListView. |
| Manages the creation and display of a confirmation dialog when attempting to delete an event.                                                                                      | **AlertDialog**: Displays the confirmation dialog. |
| Notifies the user of successful or failed actions (fetching or deleting events) via Toast messages.                                                                                | **Toast**: Displays success or error messages. |
| Fetches the updated list of events after a deletion operation.                                                                                                                  |                           |
