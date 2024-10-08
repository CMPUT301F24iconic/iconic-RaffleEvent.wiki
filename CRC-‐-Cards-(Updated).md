# Entrant

## EntrantProfileActivity

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Displays the entrant information obtained through the EntrantController (Name, Email, Phone Number, Profile Photo, Notification Preferences | EntrantController |
| Displays a button allowing the Entrant to edit their information in EntrantProfileEditActivity | EntrantProfileEditActivity |

## EntrantProfileEditActivity

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Display the entrant information values stored in Entrant obtained through EntrantController | EntrantController |
| Allow the editing and deletion of the values stored | Entrant |
| Validate edits made by the user and provide feedback if invalid edits are made | |
| Update the values in entrant if a user confirms the action | |

## EntrantController

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Store the entrant being viewed | EntrantProfileActivity |
| Get and keep the most current values in Entrant | EntrantDB |
| Get the most up to date name for the entrant from EntrantDB | Entrant |
| Get the most up to date email for the entrant from EntrantDB | |
| Get the most up to date phone number for the entrant from EntrantDB | |
| Get the most up to date profile photo for the entrant from EntrantDB | |
| Get the most up to date notification settings for the entrant from EntrantDB | |
| Tell EntrantDB to update the entrants information | |
| Tell EntrantDB to delete an Entrant | |
| Generate a profile photo for the Entrant | |
| Tell EntrantDB to add the generated profile photo | |
| Tell the Entrant class to update its values | |
| Send an Entrant to EntrantProfileActivity to be displayed | |
| Tell the EntrantDB about changes made in EntrantProfileActivity | |

## EntrantDB

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Create a new entrant with a name, email, and optional phone number | EntrantDBConnector |
| Save a custom profile photo for the entrant | Entrant |
| Update the values of the entrant in the Firebase Firestore Database | |
| Delete values for an entrant in the Firebase Firestore Database | |
| Update notification preferences for the entrant in the Firebase Firestore Database | |
| Save entrant's unique device information | |

## EntrantDBConnector

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Connects to the Firebase Firestore Database | |

## Entrant

| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Keep the entrants name | |
| Keep the entrants email | |
| Keep the entrants phone number (optional) | |
| Keep the entrants profile photo | |
| Keep the entrants unique device information | |
| Keep the entrants notification preferences | |
| Keep a list of the events the entrant has joined | Events |





# Organizer




# Admin





# Event

