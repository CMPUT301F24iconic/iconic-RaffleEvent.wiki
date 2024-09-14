# Class: EntrantProfile

| **Class**        | EntrantProfile         |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |        |
| - Save entrants name, email, and optional phone number | - UsersDB |
| - Update entrants name, email, and optional phone number | - UsersDB |
| - Save entrants custom profile photo | - UsersDB |
| - Delete entrants profile photo | - UsersDB |
| - Generate and save entrants profile photo | - UsersDB |
| - Allow entrants to choose if they want to receive notifications from organizers and admins | - EntrantNotiSettings |
| - Save entrants unique device information | - DeviceManger |

# Class: Event

| **Class**        | Event       |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Have a QRCode that entrants can scan to view event information | - QRCode |
| - Allow an entrant to join a waitlist | - EventWaitlist |
| - Allow an entrant to unjoin a waitlist| - EventWaitlist |

# Class: EventDrawManager

| **Class**        | EventDrawManager       |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Allow an entrant to accept invite to event if chosen | - EventWaitlistDraw, Event |
| - Allow an entrant to decline invite to event if chosen | - EventWaitlistDraw, Event |
| - Have a list of all chosen entrants | - EventWaitlistDraw, Event |
| - Have a list of all enrolled entrants | - Event |
| - Have a list of all canceled entrants | - Event |


# Class: EntrantEventNotifications

| **Class**        | EntrantEventNotifications        |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Send entrant notification when chosen from the waitlist draw | - EventWaitlistDraw |
| - Send entrant notification when not chosen from the waitlist draw | - EventWaitlistDraw |

# Class: OrganizerNotifications

| **Class**        | OrganizerNotifications    |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Send selected entrants notifications regarding other events | - EventWaitlistDraw, Organizer, Event |


# Class: EntrantNotiSettings

| **Class**        | EntrantNotiSettings         |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |        |
| - Prevent or allow entrant to receive notifications from admins and organizers| - EventProfile |

# Class: EventWaitlist

| **Class**        | EventWaitlist        |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Save entrants to event waitlist database | - WaitlistDB |
| - Return the list of entrants in an event | - Event, EventWaitlistDraw, Organizer |

# Class: EventWaitlistDraw

| **Class**        | EventWaitlistDraw         |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Draw entrants for the event | - EventWaitlist, EntrantEventNotifications, EventDrawManager |
| - Redraw entrant for the event | - EventWaitlist, EntrantEventNotifications, EventDrawManager |
| - Update waitlist after drawing entrants | - EventWaitlist |

# Class: QRCode

| **Class**        | QRCode        |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Sign entrant up for a specific event | - EventWaitlistDB, QRCodeScanner |
| - Show a specific events' details | - Event,  QRCodeScanner|

# Class: QRCodeScanner

| **Class**        | QRCodeScanner        |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Scans a QRCode | - Camera, QRCode |

# Class: Camera

| **Class**        | Camera         |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Camera used to view/scan external QR codes  | - QRCodeScanner |
| - Allow organizers to take photos that can be user as event posters | - EventPosterManager |

# Class: DeviceManager

| **Class**        | DeviceManager       |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Identify the device the entrant is using  | - EntrantProfile |


# Class: EventCreator

| **Class**        | EventCreator       |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Generate a new Event | - Event, Organizer |
| - Generate a unique QR code linking to the event details and event poster | - QRCode, Event, Organizer |
| - Hash the QR code data and provider the organizer access to it | SaveQRData, Organizer |
| - Optionally set a limit on the number of entrants that can join an event waitlist | Organizer, Event |
| - Save hashed QR code data to organizer events database | - Organizer |

# Class: Organizer
| **Class**        | Organizer     |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Create new events | - EventCreator |
| - View their events waitlists | - Events |
| - Select entrants to send notifications regarding other events | - EventWaitlist, OrganizerNotifications |
| - Set system to draw a specific number of entrants for an event | - Event, EventWaitlistDraw |
| - Draw a replacement entrant for an event | - Event, EventWaitlistDraw |
| - View all chosen entrants | - Event, EventDrawManager |
| - View all enrolled entrants | - Event, EventDrawManager |
| - View all canceled entrants | - Event, EventDrawManager |

# Class: EventPoster
| **Class**        | EventPoster     |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Contains visual information regarding an event | - Event |

# Class: EventPosterManager
| **Class**        | EventPosterManager     |
|------------------|-------------------|
| **Responsibilities** | **Collaborators** |
| - Allow an organizer to upload a photo serving as an event poster | - EventPoster, Event, Organizer, Camera |
| - Update existing event posters for an event | - EventPoster, Event, Organizer |