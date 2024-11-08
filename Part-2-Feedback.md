## **CMPUT 301 Team Iconic Project Part 2 Feedback**
(red part is the part that you must fix, black part is some of my recommendations that you could fix)


The Storyboard Sequence is very messy. It is really hard to read all the connections between screens. I would suggest reorganizing the location of each screen in the storyboard. 
The Home screen, Welcome screen, Map screen, Event screen, and navigation bar between User, Organizer, and Administration are unnecessarily different. For example, depending on your current setup for Users the Home screen shows nearby events and option to choose events from different categories, but for Organizer it shows the list of available events instead. Also for the navigation bar for the same third icon that looks like a calendar, for the Organizer part you are seeing it as a calendar page but for the Administration part you are seeing it as a management page. Please remember that a user can be both an entrant, an organizer, and an administrator at the same time, so most of the screens for them should be consistent at some level at least. 




User Interface Mockups and Storyboard ‐ User

Try not directly using the corresponding user story number as the name of the screen but instead come up with an unique name so that you can link to it in the coding part. 
What does the second and third icon in the navigation bar do for an entrant (general user)? Please add UI mockup for showing which screen does these icons switch users to. 
Home screen: Almost all the elements you included in this screen are unnecessary. The user should not be able to see or search for any events that they have not joined the waiting list and have not signed up for. For more details please refer to this discussion forum post: https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=2575175. I would suggest only showing the list of events that they have joined the waiting list or have signed up to on this screen. 
US 01.01.01(BLACK): I don’t think this screen is needed since the user can only see the details of the event that they have scanned the QR code for. For more details please see the same discussion forum post above. 
US 01.03.01: If you already have a button to upload profile image, I don’t think it is necessary to also allow users to tap to upload profile image at the same time since it would confuse users.
US 01.03.03 + US 01.03.02: Please pay attention that in the requirement it says that profile picture should be deterministically generated from the profile name, but this functionality can’t be seen in the UI mockup.
US 01.01.02: Join Waiting List and Leave Waiting List button should not appear at the same time. It should either display the Join Waiting List button if the user hasn't joined it yet or display the Leave Waiting List button if the user has already joined it. 
US 01.04.03: What does the Manage Notification button do? If it is just for the user to choose whether they want to receive the notification or not, then maybe you can consider replacing the buttons with some kind of switch bar or check box. 
US 01.04.01 + US 01.04.02: Please consider putting the settings button at the top of the screen instead so that users will be able to find it easier. 
US 01.06.01 + US 01.06.02: The UI design of it is generally not intuitive and shows lack of understanding of the user story: which page does the QR code lead users to? What is the relationship between this screen and screen US 01.01.02? What is the purpose of the Sign Up for Event button? Where does Scan QR Code lead us to and also what is the purpose of it? There should be more comments regarding this screen and some modifications to make it clearer. 
Missing US 01.05.01, not able to find any screen or comment showing the understanding and implementation of this specific user story requirement. 




User Interface Mockups and Storyboard ‐ Organizer

The navigation bar between pages is inconsistent: the middle button currently is sometimes for scanning, sometimes for adding facility, and sometimes for adding events. For adding facility and adding event functions please consider putting them somewhere else instead.
Home page: How do you define an event as “available” when showing them in the Home page? Does it mean that the home screen shows all the events nearby, shows all the events that the user is currently in the waitlist of, or shows all the events that they have accepted the invitation after winning the raffle? Please consider this question and add more comments regarding it. 
Create/Edit Facility page: Please consider leaving a space at the top of the screen for showing the uploaded photo. 
Upload/Update Poster Screen: This page should be directed from the Create/Edit Event page only by clicking the Upload Poster button, and shouldn’t also be directed from the Create/Edit Facility page by clicking on the Upload Photo button. They are two separate things, and the facility shouldn’t have a poster section. 
Create/Edit Event page: It seems that right now the only time that users can add a new facility is when they are creating or editing an event. Only by then they can be directed to the All Facilities page and add/choose facilities. Please reconsider this part and come up with some better design if possible. 
Waiting List Limit Popup page: Please contain either another UI mockup or a comment describing the situation in which the user does not want to set a limit. 
Waiting List page: What is the function of the filter button at top right corner? Please consider removing it if it does not have any function, or add another UI mockup for it. 


UI Mockup and Storyboard ‐ Admin

Search page: the current layout of UI for this page is a bit confusing. You are naming it as a Search page and have the search bar above, but you are also having the buttons on that page that shows different details of a specific event at the same time. Please reconsider the UI design of it, maybe try separating it into two different screens.
Admin Management Screen: If you are planning to implement it like this, please make sure to restrict the number of items that can be displayed at the same time for each of the categories, else if the list of items is too long it will take a lot of time for the administrator to go from one category to another. 
