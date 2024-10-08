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
| Store an EntrantList which is composed of all Entrants in EntrantDB | |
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
| Connects to the Firebase Firestore Database | EntrantDB |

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

## AdminFacilitiesActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Displays a list of facilities and the values stored in Facility obtained from FacilityList (from AdminController) | AdminController |
| Displays a button with each item in the list allowing the admin to delete the facility in AdminFacilityDeleteActivity | AdminFacilityDeleteActivity |

## AdminFacilityDeleteActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Allow for the deletion of the facility | AdminController |
| Update the values in facility if an admin confirms the action | Facility |

## AdminManagementActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Displays a list of events and the values stored in Event obtained from EventList (from AdminController) | AdminController |
| Displays a list of entrant profiles and the values stored Entrant obtained from EntrantList (from EntrantController) | AdminManagementEventDeleteActivity |
| Displays a list of event posters and the values stored in EventPoster obtained from EventPosterList (from EventController) | AdminManagementEntrantDeleteActivity |
| Displays a list of hashed QR codes and the values stored in QRCode obtained from QRCodeList (from QRController) | AdminManagementPosterDeleteActivity | 
| Displays a button for each item in EventList allowing the admin to delete the event in AdminManagementEventDeleteActivity | AdminManagementQRCodeDeleteActivity |
| Displays a button for each item in EntrantList allowing the admin to delete the entrant in AdminManagementEntrantDeleteActivity | |
| Displays a button for each item in EventPosterList allowing the admin to delete the image in AdminManagementPosterDeleteActivity | |
| Displays a button for each item in QRCodeList allowing the admin to delete the image in AdminManagementQRCodeDeleteActivity | |

## AdminManagementEventDeleteActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Allow for the deletion of the Event | AdminController |
| Update the values in EventList if an admin confirms the action | Event |

## AdminManagementEntrantDeleteActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Allow for the deletion of the Entrant | AdminController |
| Update the values in EntrantList if an admin confirms the action | Entrant |

## AdminManagementPosterDeleteActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Allow for the deletion of the Poster | AdminController |
| Update the values in PosterList if an admin confirms the action | Poster |

## AdminManagementQRCodeDeleteActivity
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Allow for the deletion of the QRCode | AdminController |
| Update the values in QRCodeList if an admin confirms the action | QRCode |


## AdminController
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Store the Events being viewed | AdminManagementActivity |
| Store the values of the facilities being viewed | AdminFacilitiesActivity |
| Get and keep the most current values in Admin | AdminDB |
| Get the most up to date name for the admin from AdminDB | Admin |
| Get the most up to date email for the admin from AdminDB | EntrantController |
| Get the most up to date phone number for the admin from AdminDB | EventController |
| Get the most up to date profile photo for the admin from AdminDB | EntrantDB |
| Get and store the most up to date list of entrants from EntrantList | EventDB |
| Get and store the most up to date list of events from EventList | Event |
| Get and store the most up to date list of posters from PosterList | FacilityDB |
| Get and store the most up to date list of posters from QRCodeList | |
| Store the most up to date list of facilities from FacilityList | |
| Tell EntrantDB to delete an entrant | |
| Tell EventDB to delete an event | |
| Tell EventDB to delete a poster | |
| Tell EventDB to delete a hashed QR code data | |
| Tell EventDB to update the events information | |]
| Tell FacilityDB to delete a facility | |
| Tell the Event class to update its values | |
| Send a list of entrants to AdminManagementActivity to be displayed | |
| Send a list of events to AdminManagementActivity to be displayed | |
| Send a list of posters to AdminManagementActivity to be displayed | |
| Send a list of hashed QR codes to AdminManagementActivity to be displayed | |
| Tell the EventDB about changes made in AdminManagementActivity | |
| Tell the FacilityDB about changes made in AdminFacilitiesActivity | |


## AdminDB
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Create a new admin with a name, email, and optional phone number | AdminDBConnector |
| Save a custom profile photo for the admin | Admin |
| Update the values of the admin in the Firebase Firestore Database | |
| Delete values for an admin in the Firebase Firestore Database |
| Save admin's unique device information | |

## AdminDBConnector
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Connects to the Firebase Firestore Database | AdminDB |
| Connects to the Firebase Firestore Database | EventDB |

## Admin
| **Responsibilities**                                                                                | **Collaborators**       |
|------------------------------------------------------------------------------------------------------|-------------------------|
| Keep the admins role/permissions | |
| Keep the admins unique device information | |
| Keep the admins name | |
| Keep the admins email | |
| Keep the admins phone number (optional) | |
| Keep the admins profile photo | |



# Event

