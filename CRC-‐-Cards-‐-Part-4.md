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
| Displays a list of events fetched from Firebase.                                                                                                                                   | FirebaseOrganizer|
| Allows the admin to delete events after confirming the action through a dialog.                                                                                                  | Event |
| Handles the interaction with the ListView to show event titles and respond to item clicks.                                                                                         | ArrayAdapter|
| Manages the creation and display of a confirmation dialog when attempting to delete an event.                                                                                      | AlertDialog |
| Notifies the user of successful or failed actions (fetching or deleting events) via Toast messages.                                                                                | Toast |
| Fetches the updated list of events after a deletion operation.                                                                                                                  |                           |

## CreateEventActivity
| **Responsibilities**                                                                                                                                                        | **Collaborators**                |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Initializes the UI components for creating a new event, including event details, date/time pickers, and poster upload functionality.                                           | UserController|
| Handles user input validation for the event creation form, ensuring all required fields are filled in correctly.                                                              | EventController |
| Manages the event poster upload, including image selection and preview.                                                                                                       | EventListActivity |
| Saves the event to the database after validation and image upload.                                                                                                            | FacilityController |
| Handles the navigation between different activities (home, profile, QR scanning) and provides a back button to return to the previous screen.                                 | UserControllerViewModel|
| Sets up the date and time pickers for selecting the event start and end times.                                                                                                 | User |
| Checks whether an event exists and loads existing event details if editing an event.                                                                                          | Event |
| Prefills the form with existing event data when editing an event.                                                                                                             | Facility |
| Displays a preview of the event poster before saving the event.                                                                                                               |  |
| Handles uploading the event poster to a server and saves the event information in the database.                                                                               |  |
| Validates the user input fields and shows error messages if necessary.                                                                                                       |  |
| Generates a QR code for the event and uploads it to the database after saving the event details.                                                                              |  |
| Provides navigation and event saving actions through buttons such as "Save Event" and "Upload Poster".                                                                      |  |

## EventAdapter
| **Responsibilities**                                                                                                                                                                    | **Collaborators**                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Constructs and manages the list of `Event` objects to be displayed in a `ListView`.                                                                                                      |     Event                |
| Inflates the event item layout and binds data such as the event image, title, and date to the respective views in each list item.                                                         |                      |
| Determines if the current user is the organizer of an event and shows or hides the "manage event" icon accordingly.                                                                       |                            |
| Displays the event's image with a placeholder image if the event image is not available.                                                                                                  |                        |
| Updates the view for each event item in the list, providing event details and potentially an icon for management if the user is the event organizer.                                       |                        |
| Handles the visual representation of each event item, including title, date, and image in the `ListView`.                                                                                |                  |
| Provides a customizable view for each item in the list, based on the event properties.                                                                                                   |                       |

## EventDetailsActivity
| **Responsibilities**                                                                                                                                                                    | **Collaborators**                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Displays the details of a specific event, allowing users to view event information, join/leave waiting lists, and access event location.                                                  | EventController                  |
| Manages user interactions and dynamically updates UI based on whether the user is an event organizer or participant.                                                                   | UserController                   |
| Handles geolocation services to retrieve the user's location and allow them to join the waiting list for events.                                                                         | FusedLocationProviderClient      |
| Retrieves and loads event details, including the organizer's information, and updates the UI with the relevant data.                                                                     | Event                      |
| Manages the logic for joining or leaving the event waiting list, and handling invitations for event registration.                                                                       | User                             |
| Initializes and manages asynchronous checks to ensure user, event, and organizer data are loaded before updating the UI.                                                                  |  UserControllerViewModel                       |
| Provides a dialog for the user to grant geolocation permissions before joining the waiting list.                                                                                         |  Intent (NotificationsActivity, etc.)                         |
| Loads and manages user profile data, enabling the waiting list buttons and event-specific UI updates.                                                                                   |   GeoPoint        |
| Provides methods to handle user invitations for event registration (accept/decline).                                                                                                    |                    |
| Retrieves the unique user ID for the device to help with user-specific interactions.                                                                                                    |                  |
| Facilitates navigation actions, including the ability to handle notifications and possibly open new activities (e.g., NotificationsActivity).                                             |     |

## EventDetailsForAdminActivity
| **Responsibilities**                                                                                                                                                                            | **Collaborators**                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| Displays event details and manages UI updates for an event that requires administrative functionality, such as deleting an event or a poster.                                                     | EventController                      |
| Manages the logic for displaying event information, allowing admins to interact with and modify event data.                                                                                     | UserController                       |
| Handles admin-specific actions such as deleting an event or poster.                                                                                                                               | FirebaseOrganizer                    |
| Loads and manages user profile data, enabling the update of UI elements once the user data is successfully fetched.                                                                               | GeoPoint                             |
| Ensures that both the event and user data are loaded before updating the UI with event details.                                                                                                  | Event               |
| Provides methods to confirm deletion of event data and handle related UI changes.                                                                                                                | UserControllerViewModel      |
| Initializes and retrieves the UserController instance to manage user interactions, ensuring admin access to data and actions.                                                                     |      User                 |
| Retrieves the unique user ID for the device to associate with actions or data updates for the admin user.                                                                                        |                                     |
| Fetches organizer details to display who is hosting the event.                                                                                                                                  |                              |

## EventListActivity
| **Responsibilities**                                                                                                                                                                         | **Collaborators**                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| Displays a list of events available to the user and provides navigation to other sections such as QR scanner, profile, and notifications.                                                     | EventController                       |
| Initializes views, controllers, and listeners necessary for user interactions.                                                                                                                | EventAdapter                          |
| Loads the user's profile and fetches the list of events associated with the current user.                                                                                                      | UserController                        |
| Fetches the list of events and updates the UI by notifying the event adapter to refresh.                                                                                                       | User                                 |
| Sets up navigation and UI interactions, including handling event list item clicks and other user actions.                                                                                      | Event                                 |
| Initializes necessary controllers, such as the EventController and UserController, to manage event and user data.                                                                              |     |
| Cleans up resources when the activity is destroyed.                                                                                                                                           |                                       |
| Retrieves the unique user identifier for the device based on secure settings.                                                                                                                |                                       |
| Retrieves and initializes the UserController to manage user-specific actions.                                                                                                                |                                       |

## EventListForAdminActivity
| **Responsibilities**                                                                                                                                                                         | **Collaborators**                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| Displays a list of events available to the admin user and allows navigation to other sections such as QR scanner, profile, and notifications.                                                 | EventController                       |
| Refreshes the event list when the activity resumes.                                                                                                                                           | EventAdapter                          |
| Initializes views, controllers, and listeners for user interactions.                                                                                                                          | Event                                 |
| Loads the list of all events from the database and updates the UI (RecyclerView).                                                                                                            | UserController                        |
| Sets up navigation and UI interactions, including handling event list item clicks and other user actions.                                                                                      | User               |
| Initializes necessary controllers such as EventController and UserController.                                                                                                                 |                               |
| Retrieves the unique user identifier based on the device's secure settings.                                                                                                                   |                                       |
| Cleans up resources when the activity is destroyed.                                                                                                                                           |                                       |

## EventListUtils
| **Responsibilities**                                                                                                                                                                             | **Collaborators**                   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
| Shows a dialog to display user details and provides options to cancel or delete the user.                                                                                                      | FirebaseAttendee                    |
| Deletes a user from event lists (`waitingList`, `invitedList`, `registeredAttendees`) or globally if `event` is null.                                                                          | UserController                       |
| Updates Firestore with changes to event lists after deleting a user.                                                                                                                              |       Event                      |
| Executes a callback to refresh the UI after successful deletion.                                                                                                                                  |       |
| Handles both event-specific and global deletion of users.                                                                                                                                         |                                     |

## EventManagementActivity
| **Responsibilities**                                                                                                                         | **Collaborators**                |
|------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Displays a list of events available for management by the admin.                                                                                | EventController                  |
| Allows the admin to view, manage, and remove events from the list.                                                                             | Event                           |
| Loads the list of events from the `EventController` and sets up the list view for display.                                                      |          |
| Displays an options dialog when an event is selected, offering the choice to remove the event.                                                   |                      |
| Removes the selected event and refreshes the list upon successful removal.                                                                     |             |

## EventQRViewActivity
| **Responsibilities**                                                                                                                         | **Collaborators**                |
|------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Displays the QR code for an event, allowing users to generate a new QR code or share the existing one.                                         | EventController           |
| Fetches event details and updates the UI with event information, including QR code availability.                                                |                     Event | 
| Generates a new QR code for the event and updates the event's details.                                                                          |            Bitmap | 
| Shares the event QR code via various sharing methods, mainly through email.                                                                    |              |
| Manages the visibility and actions for buttons based on event and QR code availability.                                                        |                 |

## ManageEventActivity
| **Responsibilities**                                                                                                              | **Collaborators**                  |
|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages various lists associated with an event (e.g., waiting list, attendee list, cancelled attendee list, final attendee list).   | EventController, UserController     |
| Fetches and updates event details, including organizer information, and updates the UI accordingly.                               | Event                       |
| Navigates to different activity screens for viewing or managing event lists.                                                      |      User                       |
| Initializes and manages the layout, links UI elements, and handles button clicks for navigation.                                  | QRScannerActivity   |
| Handles footer navigation logic, enabling users to go back to the event list or other sections.                                   | EventListActivity  |
| Coordinates data loading and UI updates after fetching event and organizer details.                                              | ProfileActivity                      |

## ConfirmedListActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of users who have confirmed their attendance for an event.                                                     | FirebaseAttendee     |
| Fetches event details and confirmed attendee list from Firebase and updates the UI.                                           | Event |
| Handles user clicks to show user details or profile images.                                                                   | EventListUtils        |
| Manages navigation for showing user details and profile images.                                                               |          User       |
| Initializes the RecyclerView to display the list of confirmed users, using an adapter.                                        |  UserAdapter          |
| Provides functionality to refresh the confirmed list and reload data when required.                                           |    AvatarGenerator           |
| Displays user profile images in a zoomed dialog when clicked.                                                                  |      |

## InvitedListActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of users who have been invited to an event.                                                                  | FirebaseAttendee      |
| Fetches event details and invited user list from Firebase and updates the UI.                                                 | EventController,              |
| Manages displaying the list of invited users in a RecyclerView.                                                               |  UserAdapter          |
| Initializes the RecyclerView to display the list of invited users, using an adapter.                                          |          Event              |
| Handles item clicks to show user details or profile image dialog.                                                             | User                  |
| Refreshes the invited list by clearing and reloading the list from Firebase.                                                  |       UserController            |
| Displays a notification dialog for users to send notifications to the invited list.                                            | NotificationUtils                  |
| Handles navigation to other activities like event list, profile, and QR scanner.                                              | EventListActivity, ProfileActivity, QRScannerActivity |
| Fetches user details for each user ID in the invited list and updates the RecyclerView.                                       |  AvatarGenerator  |
| Loads event details including invited list and capacity, storing the event object for reference.                             |             |
| Displays profile image for a user in a dialog when clicked.                                                                   |              |

## DeclinedListActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of users who have declined an event invitation.                                                               | FirebaseAttendee    |
| Fetches event details and declined attendee list from Firebase and updates the UI.                                            | Event     |
| Manages fetching and displaying the declined list of users in a RecyclerView.                                                  |     User      |
| Initializes the RecyclerView to display the list of declined users, using an adapter.                                         | UserAdapter          |
| Handles errors and shows toast messages when unable to fetch user data.                                                       |                               |
| Loads event details and stores the event object in the activity for reference.                                                |                             |

## WaitingListActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a waiting list of users for a specified event.                                                                      | FirebaseAttendee    |
| Allows the organizer to randomly select attendees based on event capacity.                                                    | Event     |
| Fetches and displays the waiting list of users in a RecyclerView.                                                             | User      |
| Manages setting waiting list limits and sampling attendees.                                                                  | EventController          |
| Handles event and user details fetching and updates the UI.                                                                   | UserAdapter          |
| Initializes and manages buttons for sampling attendees, setting waitlist limits, and sending notifications.                  | NotificationUtils   |
| Handles user profile image display through a dialog.                                                                         | AvatarGenerator     |
| Sends notifications to selected and non-selected users.                                                                      | Notification  |
| Updates event-related lists in Firestore based on user selections.                                                           | Firestore          |
| Handles errors and displays toast messages when user data fails to load.                                                      |                               |

# User

## User

| **Responsibilities**                                                                                                       | **Collaborators**                        |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| Represents a user in the system with attributes such as user ID, name, email, and roles.                                    | FirebaseAttendee                  |
| Manages the list of events the user is waiting for or registered for.                                                        | Event                                    |
| Handles user preferences for notifications, including win and lose notifications.                                            |     UserAdapter                                      |
| Manages user details such as username, phone number, profile image URL, and location permission.                             |                              |
| Handles adding and removing roles (e.g., "entrant", "admin") for the user.                                                    |                                          |
| Sets and retrieves user-related data, including facility ID and notification preferences.                                  |                                          |
| Manages adding event IDs to the user's waiting list and registered events.                                                   |                                          |
| Provides methods to enable/disable notifications and set preferences for specific event notifications.                      |                                          |
| Checks the user's "admin" role status.                                                                                       |                                          |

## UserController
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages user-related functionalities such as adding a user, updating profiles, uploading/removing profile images, etc.        | FirebaseAttendee, FirebaseFirestore, FirebaseStorage, StorageReference |
| Adds a new user to Firebase Firestore.                                                                                        | Firestore                           |
| Updates the profile information of an existing user.                                                                          |    User                        |
| Uploads the user's profile image to Firebase Storage.                                                                         | FirebaseStorage  |
| Removes the user's profile image from Firebase Storage.                                                                       |   StorageReference |
| Sets the notification preferences for a user (win/lose notifications).                                                        |     FusedLocationProviderClient                 |
| Fetches user data from Firebase Firestore.                                                                                    |                          |
| Retrieves the user's current location using FusedLocationProviderClient.                                                     |        |
| Fetches the list of all users from Firebase Firestore.                                                                        |                          |
| Deletes a user from Firebase Firestore.                                                                                       |                            |
| Updates the user's data in Firestore.                                                                                         |                           |
| Retrieves the MIME type of a file based on its URI.                                                                           |                                    |
| Provides callback interfaces for various user-related operations (e.g., user creation, profile update, etc.).                  |                                    |

## OnUserRetrievedListener
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Defines a callback method to notify when a user has been successfully retrieved.                                              | User                              |
| Provides the behavior for handling the retrieved user in implementing classes.                                                |                                    |
| Notifies the implementing class with the retrieved user object, or null if no user is found.                                 |                                    |

## UserAdapter
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of User objects in a RecyclerView.                                                                             | User                              |
| Binds data to individual list items and manages click actions for user details and profile image.                             |    UserViewHolder                         |
| Handles adding users to the list and refreshing the RecyclerView.                                                              | AvatarGenerator                    |
| Provides an interface for item click and profile image click listeners.                                                        |                      |
| Clears the user list and notifies the adapter of changes.                                                                      |                                    |
| Initializes and manages the ViewHolder pattern for efficient memory usage.                                                     |                                    |
| Handles user profile image loading with Glide or generates a default avatar when no image is available.                       |                                    |

## UserControllerViewModel
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages the lifecycle of the `UserController` to retain it across configuration changes.                                      | UserController                     |
| Initializes the `UserController` if it has not been created yet.                                                              |                                    |
| Provides access to the `UserController` instance for other components.                                                       |                             |
| Ensures that only one instance of `UserController` is created during the lifecycle.                                           |                                    |

## UserListActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of all users in the app using a RecyclerView.                                                                 | UserAdapter    |
| Provides options to manage user profiles, such as viewing details and deleting profile images.                               | User                              |
| Handles navigation to other activities like the Event List, QR Scanner, and Profile activities.                             | EventListActivity  |
| Initializes the `UserController` and loads the list of users.                                                                 | UserController                    |
| Updates the UI with the list of users fetched through the `UserController`.                                                  |      AvatarGenerator                               |
| Handles user interactions like profile image clicks and item clicks in the RecyclerView.                                      |         QRScannerActivity                           |
| Provides error handling for user data loading.                                                                                |    ProfileActivity         |
| Refreshes the user list by clearing and reloading the data.                                                                   |                       |
| Manages user profile image dialog, including displaying and deleting the profile image.                                       |            |
| Navigates to appropriate activities based on button clicks.                                                                  |                                    |

## AdminProfileActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of user profiles for administrators to manage.                                                                | FirebaseOrganizer             |
| Fetches and displays user profiles from Firebase using `FirebaseOrganizer`.                                                    | User                 |
| Allows administrators to delete user profiles through a confirmation dialog.                                                  |            |
| Initializes and sets up a ListView to display user profiles.                                                                  |                |
| Handles user profile item clicks and shows a confirmation dialog for profile deletion.                                        |                   |
| Manages refreshing the user profile list after a successful profile deletion.                                                 |                   |
| Provides error handling and shows toast messages for loading and deletion errors.                                             |                               |

## NewUserActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Provides a user interface for creating a new user and entering their name.                                                   | UserController,                |
| Initializes views and controllers for user interaction.                                                                       | UserControllerViewModel            |
| Handles user input, validates the name, and creates a new user in the system.                                                  | User                   |
| Manages the event listener for the "Join App" button click and triggers user creation.                                        | UserController                     |
| Displays toast messages for success or error during account creation.                                                         |                             |
| Navigates to the Event List screen after successful account creation.                                                         |                             |
| Retrieves the device's unique ID for use as the user ID.                                                                      |                    |
| Handles errors by displaying an error message if the user name is empty or if the account creation fails.                     |                           |
| Manages the destruction of the activity and releases resources as needed.                                                     |                                    |

## ProfileActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages the user's profile, including viewing, editing, and uploading profile information.                                    | User            |
| Initializes and sets up the profile UI elements for viewing and editing user data.                                           |   UserController  |
| Handles the uploading and removal of profile images.                                                                          | AvatarGenerator    |
| Validates profile changes and displays the save button when changes are detected.                                             |                            |
| Allows the user to select an image from the gallery and handles the result.                                                  |                             |
| Ensures that the profile data is saved or discarded with proper user feedback and navigation.                                 |       |
| Validates email format and ensures all inputs are properly formatted.                                                         |               |
| Handles back navigation and alerts the user if there are unsaved changes.                                                     |                        |
| Saves profile data to the database and updates the UI with the new data.                                                      |                      |
| Generates and displays an avatar for the user if no profile image is available.                                               |                     |
| Loads and updates the user's profile data from the UserController.                                                             |                      |
| Retrieves the user's unique ID for use in profile management.                                                                  |                    |
| Cleans up any resources when the activity is destroyed.                                                                       |                                    |

## ProfileManagementActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages a list of user profiles, allowing for the removal of selected profiles.                                                | UserController                     |
| Loads the list of user profiles by fetching data from the UserController and displays it in a ListView.                      | User              |
| Displays a dialog for each profile with options to either remove or cancel the removal of the profile.                        |                        |
| Handles the removal of a user profile by calling the UserController to delete the profile from the database.                 |                     |
| Displays a toast message when a profile is successfully removed or if there’s an error.                                       |                            |
| Initializes the layout, UserController, and the ListView when the activity is created.                                        |           |
| Updates the ListView with the latest user profile data after a profile is removed.                                            |                       |
| Handles errors during the loading of profiles and shows an error message if needed.                                           |                               |
| Provides navigation back to previous screens once the user finishes managing profiles.                                        |                                    |

## RoleSelectionActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays options for the user to select between different roles (e.g., Entrant/Organizer or Admin).                          | EventListActivity, AdminHubActivity|
| Navigates the user to the appropriate activity based on their role selection.                                                | Intent, RoleSelectionActivity      |
| Sets up the layout and assigns actions to the role selection buttons.                                                         |             |
| Handles the role selection events for both Entrant/Organizer and Admin roles.                                                |                                    |
| Launches the corresponding activity when a role is selected (e.g., EventListActivity for Entrant/Organizer or AdminHubActivity for Admin). |                                    |
| Initializes the UI and listens for role selection events when the activity is created.                                       |                                    |

# Facility

## Facility
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Represents a facility associated with an event, containing details such as name, location, additional info, and creator.    | User                               |
| Stores the unique ID, name, location, and creator (organizer) for each facility.                                             |    Firestore                                 |
| Provides getters and setters for the facility's attributes such as ID, name, location, additional info, and creator.        |                                    |
| Supports serialization for Firestore data storage and retrieval.                                                              |                         |
| Initializes the facility with required fields: name, location, and creator.                                                  |                              |

## FacilityController
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Handles the business logic for creating, fetching, updating, and deleting facilities.                                         | FirebaseOrganizer                 |
| Facilitates operations like checking if a user already has a facility, creating or updating a facility, and handling callbacks. | Facility                          |
| Manages callbacks for facility-related actions such as creation, update, fetch, and deletion.                                 | FacilityCreationCallback, FacilityUpdateCallback |
| Coordinates communication between the app and Firebase for facility-related operations.                                       | FacilityFetchCallback, FacilityListCallback |
| Initiates creation of a facility and updates the user's profile with the new facility information.                           | User                               |
| Retrieves a list of all facilities or a specific facility based on the user ID.                                               |                                    |
| Deletes a facility from the system.                                                                                           |                                    |
| Manages Firebase interactions through the `firebaseOrganizer` object.                                                       |                                    |


## AdminFacilityActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of facilities in a `ListView` for the admin to manage.                                                        | FirebaseOrganizer                 |
| Loads the list of facilities from Firebase and updates the UI.                                                                | Facility                          |
| Shows a confirmation dialog for the admin to delete a facility.                                                                |                 |
| Deletes the selected facility from Firebase and refreshes the list of facilities.                                             |                                    |
| Handles errors during facility deletion and provides feedback via toast messages.                                            |                                    |
| Provides an interface for administrators to view and manage facilities, including the ability to delete them.                 |                                    |

## CreateFacilityActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a form for creating or updating a facility.                                                                          | FacilityController |
| Saves a new facility to the database or updates an existing one.                                                              | UserController           |
| Validates input fields and displays error messages if validation fails.                                                       | Facility                    |
| Loads the current user's profile information from the database.                                                               |      CreateEventActivity                |
| Navigates to different activities based on the user's actions (e.g., creating an event, viewing event list).                  |   |
| Handles navigation actions through a top and bottom navigation bar.                                                           |                 |
| Prefills the form with existing facility details if updating an existing facility.                                            |                           |
| Handles errors during facility creation and updates, displaying relevant messages to the user.                                |                              |
| Initializes the controllers and sets up listeners for the save button and navigation buttons.                                 |  |


## FacilityAdapter
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of facilities in a RecyclerView.                                                                               | Facility                           |
| Binds each facility's data to a view (name, location, creator) in the RecyclerView item.                                      |     FacilityViewHolder            |
| Listens for item clicks on the facility and triggers a callback.                                                              |                |
| Updates the list of facilities and refreshes the RecyclerView display.                                                        |                      |
| Provides an interface for handling item clicks on facility list items.                                                         |                 |
| Creates and binds view holders for facility items in the RecyclerView.                                                         |                 |
| Sets the item click listener for facilities.                                                                                   |                 |

## FacilityListForAdminActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of facilities for the admin to manage.                                                                       | Facility    |
| Fetches and updates the list of facilities in the RecyclerView.                                                               | FacilityController                 |
| Initializes and sets up the RecyclerView and its adapter.                                                                     | FacilityAdapter   |
| Handles user interactions with the footer buttons (home, QR, profile).                                                        | EventListActivity, QRScannerActivity, ProfileActivity |
| Handles item clicks on facility list and displays facility details in a dialog.                                                | FacilityDetailsDialog     |
| Deletes a facility and refreshes the list after successful deletion.                                                           |          |
| Binds the appropriate actions for the back button.                                                                            |                        |
| Loads the list of facilities from the controller and updates the UI accordingly.                                              | |
| Shows error messages in case of failures (e.g., when facilities cannot be loaded or deleted).                                 |                             |

# Notification

## Notification
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Stores information about a notification sent to a user.                                                                        |                                    |
| Manages the notification's unique ID, user ID, event ID, message, and read status.                                            |                                    |
| Provides getter and setter methods for notification properties (e.g., notificationId, userId, eventId, message, etc.).        |                                    |
| Tracks whether the notification has been read.                                                                                |                                    |
| Allows setting and getting the event title associated with the notification.                                                  |                                    |
| Defines the notification type (e.g., lottery result, event update).                                                            |                                    |
| Provides methods to manipulate notification properties such as read status, message, and type.                                |                                    |

## NotificationController
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages notifications for users, including sending, fetching, and marking them as read.                                      | FirebaseAttendee                   |
| Sends new notifications to the Firebase Firestore database.                                                                  | Notification                       |
| Retrieves notifications for a specific user from Firebase.                                                                   | FirebaseFirestore                   |
| Marks a notification as read by updating its status in Firebase.                                                             | SendNotificationCallback,          |
|                                                                                                                             | GetNotificationsCallback           |
| Handles callbacks for sending, fetching, and updating notifications.                                                         | MarkNotificationAsReadCallback     |
| Defines callback interfaces for various notification operations (send, fetch, mark as read).                                 |                                    |

## NotificationAdapter
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Binds a list of notifications to a ListView and displays each notification in a custom layout.                                 | Notification                       |
| Inflates a custom layout for each notification item in the ListView.                                                           |                           |
| Displays the notification message in the `TextView` of the list item.                                                          |                           |
| Manages the creation and recycling of views for displaying notifications.                                                     |       |

## NotificationsActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of notifications for the user.                                                                                 | NotificationController             |
| Initializes views like buttons, ListView, and navigation components.                                                           | UserController |
| Sets up listeners for buttons to handle navigation and actions.                                                                |  User                         |
| Fetches notifications from the NotificationController and updates the UI.                                                      | NotificationAdapter                |
| Manages the navigation between different parts of the app (home, profile, QR, settings).                                      | NotificationSettingsActivity, EventListActivity, QRScannerActivity, ProfileActivity |
| Initializes the user controller and fetches user profile information from Firebase.                                           |     UserControllerViewModel                          |
| Handles back button and other footer buttons' click events.                                                                    |                                  |

## NotificationSettingsActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays and manages user notification preferences (win, lose, enable notifications).                                          | UserController              |
| Initializes views (switches, buttons) and sets up listeners for user interactions.                                             | UserControllerViewModel           |
| Saves and updates the user's notification settings when the save button is clicked.                                           |      User        |
| Loads and displays the user's current notification preferences.                                                               |        NotificationsActivity, EventListActivity, QRScannerActivity, ProfileActivity           |
| Handles user interactions with notification switches and navigation buttons.                                                   |  |
| Ensures that the save button is visible when changes to notification preferences are made.                                    |                                |
| Manages navigation to other activities such as `NotificationsActivity`.                                                        |                                  |
| Checks for notification permission (POST_NOTIFICATIONS) when enabling notifications.                                          |        |

## NotificationUtils
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a dialog for the organizer to compose and send a custom notification to users.                                       | Event                       |
| Validates the notification message to ensure it is not empty before sending.                                                  | User  |
| Sends a notification to a list of users with a message and event details.                                                     | NotificationController             |
| Handles sending notifications asynchronously and provides success/error feedback.                                            |     |
| Dismisses the dialog once all notifications are sent or if an error occurs.                                                  |                         |
| Updates the UI with a toast message upon completion of notification sending.                                                  |                              |

## FirestoreListenerService
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Listens for updates in the Firestore "Notification" collection and generates system notifications based on changes.           | FirebaseFirestore    |
| Creates a notification channel for app notifications if the SDK version is 26 or higher.                                      | Notification  |
| Generates system notifications for the device based on notification data from Firestore.                                      | |
| Handles the lifecycle of a listener that listens for updates and changes in the Firestore "Notification" collection.          |             |
| Retrieves the unique device ID to associate with the user for personalized notifications.                                    |                    |
| Cleans up and removes the Firestore listener when the service is destroyed.                                                   |                |
| Displays notifications on the device using NotificationManager when new notifications are received.                          |           |

# QRCode

## QRCodeData
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Represents data for a QR code used in the raffle event.                                                                     | Firestore                          |
| Provides methods to get and set the unique ID, name, and URL of the QR code.                                                 |                                    |
| Compares two QRCodeData objects to check if they are equal based on their fields.                                             |                                    |
| Generates a hash code for the QRCodeData object, using its fields.                                                           |                                    |
| Allows Firestore serialization for storing QR code data.                                                                    |                                    |

## QRCodeController
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages QR code data related to events in Firestore.                                                                           | QRCodeData                        |
| Retrieves all QR code data from the "Event" collection in Firestore.                                                          | FirebaseFirestore                  |
| Handles Firestore callbacks for fetching QR code data and deleting QR code from events.                                        | GetQRCodeDataCallback              |
| Deletes QR code data from a specified event document in Firestore.                                                             | FirestoreUpdateCallback            |
| Provides callback interfaces for handling successful and error responses for QR code data retrieval and deletion operations.   |                                    |

## QRCodeGalleryActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a gallery of QR codes in a RecyclerView.                                                                              | QRCodeController                   |
| Fetches QR code data from Firestore and updates the UI accordingly.                                                           | QRCodeGalleryAdapter               |
| Handles item clicks on QR codes and shows a confirmation dialog for deletion.                                                 | QRCodeData                         |
| Manages navigation for footer buttons (Home, QR Scanner, Profile).                                                             | EventListActivity, QRScannerActivity, ProfileActivity |
| Initializes and sets up the RecyclerView with the `QRCodeGalleryAdapter`.                                                     |                        |
| Handles errors and shows toast messages for failures in fetching or deleting QR code data.                                   |                              |
| Refreshes the QR code list after successful deletion of a QR code.                                                           |                                    |

## QRCodeGalleryAdapter
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of QR codes in a RecyclerView.                                                                                | QRCodeData                         |
| Loads and binds QR code images and event names into the RecyclerView items.                                                   | QRCodeViewHolder            |
| Handles item clicks and triggers the associated click listener.                                                                | QRCodeClickListener                |
| Updates the QR code list dynamically when new data is available.                                                               |                        |
| Manages the binding of QR code data to UI components (e.g., image view and text view).                                        |                                    |
| Provides a method for updating the displayed QR code list.                                                                     |                                    |

## QRScannerActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Scans QR codes using the device's camera and processes the QR code data.                                                      | EventController  |
| Initializes the barcode scanner and camera source for QR code detection.                                                      |  BarcodeDetector      |
| Toggles the flashlight on or off for scanning in low-light conditions.                                                        | Camera                             |
| Displays QR code data in a text view and processes the scanned data to trigger event-related actions.                        | QRCodeData    |
| Requests camera and location permissions, and handles the permissions result.                                                 | SurfaceView          |
| Redirects the user to the event details page upon scanning a QR code.                                                         | EventDetailsActivity               |
| Handles the scanning wave animation during QR code scanning.                                                                  | ScanningWave                       |
| Displays error dialogs and handles issues related to QR code scanning or missing QR code.                                    |    CameraSource               |
| Initializes the camera preview and barcode processor for real-time scanning.                                                  |          |
| Retrieves and processes the user's unique Android device ID.                                                                  |      |
| Releases resources associated with camera and barcode detection when the activity is destroyed.                               |      |

## AdminQRCodeActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of QR codes fetched from Firebase for administrators to manage.                                               | FirebaseOrganizer    |
| Fetches QR codes from Firebase and populates the ListView with QR code names.                                                 |   QRCodeData  |
| Sets up a click listener on each item in the ListView to allow for QR code deletion.                                           |                             |
| Shows a confirmation dialog when an administrator attempts to delete a QR code.                                               |                        |
| Deletes the selected QR code from Firebase and refreshes the list upon success.                                                |                 |
| Handles errors by displaying toast messages when QR codes cannot be loaded or deleted.                                        |                              |
| Initializes the QR code list and sets the ListView with a custom adapter for displaying QR code names.                      |  |

## DisplayQRCodeActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Initializes the activity layout and sets up click listeners for user interactions.                                            | EventController  |
| Creates a new event and saves it to Firebase when the "Create Event" button is clicked.                                         | Event             |
| Displays a QR code for the event when the "Show QR Code" button is clicked.                                                   |       User            |
| Loads the user profile information from Firebase when the activity is initialized.                                            | UserController               |
| Initializes the user controller with the user's device ID.                                                                     | UserControllerViewModel     |
| Handles errors by printing messages when user data cannot be fetched.                                                          |                         |
| Fetches and displays user information by using a callback to handle the response.                                             |   |
| Retrieves the user's device ID from settings for controller initialization.                                                   |                           |

# ImageData

## ImageData
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Stores image data, including an image ID, title, and URL.                                                                     |                                    |
| Provides methods to get and set the image ID, title, and URL.                                                                 |                                    |
| Compares two `ImageData` objects for equality based on their attributes.                                                      |                                    |
| Generates a hash code for `ImageData` objects based on their attributes.                                                      |                                    |
| Initializes the `ImageData` object with default or specified values.                                                           |                                    |
| Provides accessors and mutators for the image's ID, title, and URL.                                                           |                                    |

## ImageController
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages interaction with Firestore to retrieve and delete image data.                                                          | FirebaseFirestore                   |
| Retrieves all images stored in the Firestore database and converts them into `ImageData` objects.                             | ImageData                          |
| Deletes a specific image from Firestore by its image ID.                                                                       |      DeleteImageCallback                               |
| Handles success and error callbacks when retrieving or deleting images from Firestore.                                          | ImageListCallback                  |
| Provides methods for fetching images and deleting images through callback interfaces.                                          |                |
| Initializes the Firestore instance for interaction with the Firestore database.                                                |                                    |

## ImageManagementActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of images fetched from the `ImageController`.                                                                  | ImageController                    |
| Fetches the list of images and updates the UI by populating a `ListView` with image titles.                                   | ImageData                          |
| Handles user interaction with the list of images by displaying options to remove an image.                                     |                |
| Manages showing a dialog for confirming the removal of an image.                                                                |                        |
| Removes a selected image from the database using the `ImageController` and refreshes the list of images.                       |                              |
| Displays error messages when images fail to load or delete.                                                                    |                                    |
| Initializes the activity, sets up the layout, and calls methods to load and display the images.                                |                                    |

## AdminImageActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Displays a list of images fetched from Firebase in a `ListView`.                                                               | FirebaseOrganizer                  |
| Allows administrators to delete selected images by showing a confirmation dialog.                                             | ImageData                          |
| Fetches and displays the image titles from Firebase, updating the list view.                                                  |               |
| Handles errors and shows toast messages when unable to fetch or delete images.                                                 |                               |
| Refreshes the image list after a successful image deletion.                                                                   |                        |
| Initializes the layout and sets up the `ListView` for image management.                                                       |                                    |

# Firebase

## FirebaseAttendee
| **Responsibilities**                                                          | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages user profiles, events, event registration, waiting lists, notifications, and event media.                            | FirebaseFirestore, FirebaseStorage, FirebaseMessaging |
| Updates, fetches, and deletes user profiles and their associated data from Firebase.                                          | UserController               |
| Manages user preferences such as notification settings and event participation (win/lose preferences).                       | User                                |
| Retrieves event details, event lists, and updates event details in Firebase.                                                 | Event           |
| Manages event invitations, waiting list additions, and event registrations.                                                 |      EventController         |
| Manages notifications related to events and users, including sending draw and general notifications.                        | Notification  |
| Uploads event media, including event posters and QR codes, to Firebase Storage.                                               |      NotificationController          |
| Handles QR code scanning and adding users to event waiting lists.                                                           |            |
| Handles errors and invokes callbacks for success or failure in operations such as user and event management.                |           |

## FirebaseOrganizer
| **Responsibilities**                                                                                                         | **Collaborators**                  |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Manages Firebase database operations for creating, deleting, and fetching data related to users, facilities, events, images, and QR codes. | FirebaseFirestore                  |
| Handles CRUD operations for facilities, events, users, QR codes, and images in the Firestore database.                    | Facility  |
| Provides callbacks for success and error handling during database interactions.                                            | Event |
| Defines callback interfaces for various operations to provide success or error results.                                    |  User|
| Manages the Firestore database instance and initializes it for various operations.                                          |       ImageData, QRCodeData            |

# Miscellaneous

## MainActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  | 
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------| 
| Initializes the user controller and sets up the app for user interaction.                                                    | UserControllerViewModel            | 
| Checks if the user exists and navigates to the appropriate screen based on their role.                                        | UserController                    | 
| Redirects new users to the registration screen and existing users to the event list.                                          | NewUserActivity | 
| Handles initialization errors and displays appropriate error messages.                                                       |       EventListActivity                         | 
| Manages navigation to other activities, such as the event list or registration.                                               | FirestoreListenerService           | 
| Fetches user information asynchronously and decides the next step based on whether the user exists or not.                  | User                             | 
| Displays toast messages for errors or important information.                                                                  |                            | 
| Cleans up resources when the activity is destroyed.                                                                            |                                |

## MapActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  | 
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------| 
| Displays a map showing the locations of entrants for a specific event.                                                          | EventController                    | 
| Initializes the map and retrieves event details such as event ID and title.                                                     |     GoogleMap              | 
| Handles user navigation through a navigation drawer and footer buttons for various app activities.                              | EventListActivity, QRScannerActivity, ProfileActivity | 
| Manages the geolocation status and updates the UI accordingly if geolocation is disabled for the event.                         |     EventMapCallback                           | 
| Adds markers for entrant locations on the map for the specified event.                                                           | GeoPoint | 
| Fetches event and entrant data and adds location markers to the map.                                                             |     SupportMapFragment               | 
| Handles the map’s visibility and displays placeholder text if no entrants are available.                                         |    MarkerOptions                            | 
| Navigates the user to other activities such as home, profile, or QR scanner.                                                    |                                | 
| Responds to map initialization and ensures the map displays correctly once ready.                                               |       | 
| Displays appropriate messages if event or entrant location data cannot be fetched.                                               |                                | 

## AdminHubActivity
| **Responsibilities**                                                                                                         | **Collaborators**                  |  
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------| 
| Provides access to various administrative functionalities such as managing users, events, QR codes, and facilities.           | UserListActivity  | 
| Displays buttons for managing different aspects of the application (users, events, QR codes, facilities).                   |     RoleSelectionActivity                           | 
| Navigates to appropriate activities for managing users, events, QR codes, and facilities.                                    |        FacilityListForAdminActivity                        | 
| Allows navigation back to the role selection screen.                                                                          |   QRCodeGalleryActivity          | 
| Ensures that only authenticated users can access administrative functionalities (though password check is commented out).    |       EventListForAdminActivity                         | 
| Initializes UI elements and sets up listeners for the buttons in the admin hub.                                                |                                | 

## DrawerHelper
| **Responsibilities**                                                                                                         | **Collaborators**                  | 
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------| 
| Sets up the navigation drawer, including user profile and menu buttons.                                                        | UserController, FacilityController  | 
| Fetches and displays user information in the navigation drawer, including profile photo and admin panel.                     | User                               | 
| Configures menu items for "Create Event" and "Create Facility" actions based on user data.                                     | CreateEventActivity, CreateFacilityActivity | 
| Handles the display and navigation of admin panel features, if the user has admin privileges.                                 | UserListActivity, EventListForAdminActivity, QRCodeGalleryActivity, FacilityListForAdminActivity | 
| Sets up event listener for profile photo to navigate to the ProfileActivity.                                                   | ProfileActivity                    | 
| Sets up event listeners for admin and menu buttons for managing users, events, QR codes, and facilities.                      | UserListActivity, EventListForAdminActivity, QRCodeGalleryActivity, FacilityListForAdminActivity | 
| Displays a fallback avatar or default profile photo if the user has no profile image.                                         | AvatarGenerator             | 
| Displays an error message in case of failure to fetch user data or facility information.                                      |                              | 

## AvatarGenerator | **Responsibilities**                                                                                                         | **Collaborators**                  | 
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------| 
| Generates a circular avatar image using the user's initials.                                                                  | Bitmap, Canvas, Paint              | 
| Draws a colored circle and the user's initials inside it based on the provided name.                                           |                                    | 
| Creates a unique color for each avatar based on the user's name.                                                              |                                    | 
| Extracts initials from the user's name to display within the avatar.                                                           |                                    | 
| Handles the case where the user's name is null or empty by creating a default avatar.                                          |                                    | 
| Returns a Bitmap representing the generated avatar image with initials centered inside.                                        |                                    | 






