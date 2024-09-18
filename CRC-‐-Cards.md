# EntrantProfile

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| - Save entrant's name, email, and optional phone number                                                | - UsersDB                 |
| - Update entrant's name, email, and optional phone number                                               | - UsersDB                 |
| - Save entrant's custom profile photo                                                                  | - UsersDB                 |
| - Delete entrant's profile photo                                                                       | - UsersDB                 |
| - Generate and save entrant's profile photo                                                            | - UsersDB                 |
| - Allow entrants to choose if they want to receive notifications from organizers and admins            | - EntrantNotiSettings      |
| - Save entrant's unique device information                                                             | - DeviceManager           |

# UserSignIn

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Sign user in through their unique device information | - DeviceManager, EntrantProfile |

# UserSignUp

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Sign user in through their unique device information | - DeviceManager, EntrantProfile |

# Event

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Have a QRCode that entrants can scan to view event information | - QRCode |
| - Allow an entrant to join a waitlist | - EventWaitlist, QRCode |
| - When an entrant joins a waitlist, get their geolocation and save it to organizer database | - GeoLocation, EntranProfile, Organizer |
| - Allow an entrant to unjoin a waitlist| - EventWaitlist, QRCode |
| - Have a waitlist containing all entrants for the event | - EventWaitlist |
| - Have lists of all chosen, cancelled, and enrolled entrants for the event | - EventDrawManager |

# EventDrawManager

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Allow an entrant to accept invite to event if chosen | - EventWaitlistDraw, Event |
| - Allow an entrant to decline invite to event if chosen | - EventWaitlistDraw, Event |
| - Have a list of all chosen entrants | - EventWaitlistDraw, Event |
| - Have a list of all enrolled entrants | - Event |
| - Have a list of all canceled entrants | - Event |
| - Only allow organizers to view the lists | - Organizer |
| - Cancel a user if they decline an invite to an event | - Event, EntrantProfile |


# EntrantEventNotifications

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Send entrant notification when chosen from the waitlist draw | - EventWaitlistDraw |
| - Send entrant notification when not chosen from the waitlist draw | - EventWaitlistDraw |

# OrganizerNotifications

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Send selected entrants notifications regarding other events | - EventWaitlistDraw, Organizer, Event |
| - Send notifications to all chosen or selected entrants | - EventWaitlistDraw, Organizer, Event |
| - Send notifications to all entrants in a waitlist | - EventWaitlistDraw, Organizer, Event |


# EntrantNotiSettings

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Prevent or allow entrant to receive notifications from admins and organizers| - EventProfile |

# EventWaitlist

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Return the list of entrants in an event | - Event, EventWaitlistDraw, Organizer |

# EventWaitlistDraw

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Draw entrants for the event | - EventWaitlist, EntrantEventNotifications, EventDrawManager |
| - Redraw entrant for the event | - EventWaitlist, EntrantEventNotifications, EventDrawManager |
| - Update waitlist after drawing entrants | - EventWaitlist |

# QRCode

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Sign entrant up for a specific event when scanned | - FirebaseDatabases, QRCodeScanner, Event |
| - Show a specific events' details | - Event,  QRCodeScanner|

# QRCodeScanner

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Scans a QRCode | - Camera, QRCode |

# Camera

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Camera used to view/scan external QR codes  | - QRCodeScanner |
| - Allow organizers to take photos that can be user as event posters | - EventPosterManager |

# DeviceManager

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Identify the device the entrant is using  | - EntrantProfile |

# GeoLocation

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Obtain users device location | - EntrantProfile |
| - Save geolocation information to organizers database | - Event, EntrantProfile, Organizer, FirebaseDatabases |

# GeoMap

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Load a map for a specific organizer containing pins of where entrants joined the waitlist for an event | - Event, Organizer, FirebaseDatabases |


# EventCreator

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Generate a new Event | - Event, Organizer |
| - Generate a unique QR code linking to the event details and event poster | - QRCode, Event, Organizer |
| - Hash the QR code data and provider the organizer access to it | FirebaseDatabases, Organizer |
| - Optionally set a limit on the number of entrants that can join an event waitlist | Organizer, Event |
| - Save hashed QR code data to organizer events database | - Organizer |

# Organizer

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Create new events | - EventCreator |
| - View their events waitlists | - Events |
| - Select entrants to send notifications regarding other events | - EventWaitlist, OrganizerNotifications |
| - Set system to draw a specific number of entrants for an event | - Event, EventWaitlistDraw |
| - Draw a replacement entrant for an event | - Event, EventWaitlistDraw |
| - View all chosen entrants | - Event, EventDrawManager |
| - View all enrolled entrants | - Event, EventDrawManager |
| - View all cancelled entrants | - Event, EventDrawManager |
| - View where entrants joined event waitlist from | - GeoMap, Event |

# EventPoster

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Contains visual information regarding an event | - Event |

# EventPosterManager

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Allow an organizer to upload a photo serving as an event poster | - EventPoster, Event, Organizer, Camera |
| - Update existing event posters for an event | - EventPoster, Event, Organizer |


# FirebaseDatabases

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Add users to the database containing the waitlist for an event | - QRCode, Event |
| - Add event QRCodes into specific organizers databases | - EventQRCreator, Organizer |
| - Add entrants geolocation when they join an event to organizer database | - GeoLocation |
| - Delete an event from the events database | - Administrator, Event |
| - Delete an entrant from the UsersDB | - EntrantProfile, Administrator |
| - Delete images from database | - Administrator, Event |
| - Delete a hashed QR code from an organizers database | - Organizer, Event, FirebaseDatabase |
| - Allow administrators to view events, profiles and images in databases | - Administrator |
| - Delete facilities from database | - Administrator |

# Administrator

| **Responsibilities** | **Collaborators** |
|------------------|-------------------|
| - Remove events from application and database | - Event, FirebaseDatabases |
| - Remove entrant profiles | - EntrantProfile, FirebaseDatabase |
| - Remove images | - Event, FirebaseDatabase |
| - Remove hashed QR Code data | - Event, Organizer, FirebaseDatabase |
| - Browse events | - FirebaseDatabase |
| - Browse profiles | - FirebaseDatabase |
| - Browse Images | - FirebaseDatabase |
| - Remove facilities that violate app policy | - FirebaseDatabase |