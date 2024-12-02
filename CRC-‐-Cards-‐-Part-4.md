# Model

## Event
| **Responsibilities**                                                                                                                                         | **Collaborators**        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| Represents an event within the raffle system, storing event details such as title, description, location, date, time, and attendee lists                      | None                     |
| Handles operations related to attendees, such as adding to or removing from waiting, registered, declined, or invited lists                                   | None                     |
| Manages event properties such as geolocation requirements, maximum attendees, and waiting list limits                                                         | None                     |
| Generates and retrieves event-related QR code and its URL                                                                                                     | None                     |
| Tracks the organizer and facility IDs associated with the event                                                                                               | None                     |
| Stores and retrieves locations where entrants joined the waiting list                                                                                        | None                     |
| Initializes default values for key attributes like waiting list, registered attendees, and maximum attendees                                                  | None                     |
| Provides utility methods to check limits on attendees and waiting lists                                                                                       | None                     |
