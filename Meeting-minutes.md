# Oct 11

## Luke:
For storyboards: make sure to include user stories by arrows
For my backlog issues, add risk assessment and storyboard to label
Make sure to add notification bell to certain things
Add user story label to backlog
Crc cards:
- Class name
- responsibilities(what it knows and does
- Collaborators who it works with
- Write all nouns, determine which are most important so forth
For storyboard include user story numbers

# Oct 16

## Andrew:

dividing up CRC classes:
* andrew - user and its subclasses, lottery, reservation
* sora - searchview, searchmodel, searchcontroller, campsite
* luke - calendarview, calendarmodel, calendarcontroller, notification
* zellin - photocarousel, campsiteview, ratingassigner, lottery

other notes

* email TA regarding MVC
* make sure everybody has their deliverables monday night

# Oct 20th

## Luke

To do list for week:

Fire base question

Implement asap for testing purposes
Make so you can add a user, campsite, reservation

Classes more depth/ UML: 
Meeting to discuss further
Group activity
Implement main screens, so you can bounce between(UI) (Campsite owner and User

Implement log in/ user creation
Implement:
US 01.01.04 As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating.
US 01.01.05 As an entrant, I want to see details of a campsite.
US 02.01.01 As a campsite owner, I want to register my campsite with the app.
US 02.01.02 As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags.
US 02.01.03 As a campsite owner, I want to update details about my campsite.
US 02.01.04 As a campsite owner, I want to view details of my campsite.
US 02.03.01 As a campsite owner, I want to view a list of my campsites.



Make sure you upload code asap because stuff is so interconnected


Maybe cut some of the user stories we talked about doing, start with bare minimum, don’t over commit

DO comments from the start, they are to help us

We need testing, code functionality

UI testing maybe leave for last week

For each user story, maybe write one test

Get some more model based testing working first

Keep meeting minutes as much as we can

Each of us needs to write a what I did document per week (Weekly check in page on wiki)


# Oct 22nd

## Luke
Uche and I made skeleton code for the classes User, Entrant and Campsite owner, adding empty functions to be implemented, and figuring out who stores what. I added the to the android studios projects as files so make sure you pull form the main branch next tiem you are working to get those. Other than that, we talked about a potential wow factor being stored search history for the search bar(just implementing a saved stack, stored in the according user)



# Oct 23nd

## Luke


Database team: 
Updated implementation regarding device Id: user story regarding identification based on devices started(a few steps to go to fully implement but almost there

Fire base updated to match

Updated user classes

Got firebase functioning with android studios


Broke up work:
Sora going to implement user functionality(also tied to firebase) and some of the corresponding functions for Campsite owner and Entrant

Luke is going to do: Campsite class implementation: making all details be attached, functions to update them, delete them, etc. (May try to get the map function working since it is technically part of (02.01.02) Though this would only be so far as putting in a pin/ address on a map, not interacting with it.(Really I am just implementing campsite class lol
 
Andrew is managing the database itself, (how to get device ID, make sure it is running correctly and used to identify a user/ store information for that user, how to upload campsites and stuff ot the database itself and make sure they are added with data, etc.


Waiting on response regarding security before admin account creation, and both teams agree that on any kind of account creation, should get a thing to input a display name and (optional phone and username and photo) toggle notifications right away, and choose what kind of account you are making(with admin potentially hidden depending on discussion form response)

We sorted some issues regarding firebase files to make sure could actually run the project(Should all be sorted if and when anyone makes a branch going forwards)

## Uchenna 

UI Team:

Discussed how many screens are needed for the first 7 decided user stories (US 01.01.04, 01.01.05, 02.01.01, 02.01.02, 02.01.03, 02.01.04, 02.03.01).

Decided a template screen will be made first, which will be the main standpoint of the UI. Every other screen is built by copying it, so the header and footer stay consistent across pages.

Divided the work:
Audrey: screens for US 02.01.01 (register campsite) and US 02.01.02 (campsite information for the owner)
Zelin (Kaito): screens for US 02.01.04 (owner views details of their campsite) and US 02.03.01 (owner's list of campsites)
Uchenna: template screen, plus US 01.01.04 and 01.01.05 (entrant campsite summary and details screens)

Once the screens are done, we'll come together to connect them, since several of them are interconnected.

# Nov 3

## Luke

Luke: Finish lotteries up to what we hd talked about
Update buttons
Write tests for lotteries and campsite update backend
Andrew:
- UML
- slight changes for user storage
Sora: rewrite User

UI team:

Update screens for user merge
Write ui based tests


Luke TODO for lotteries:
Return lists of winners, entries, waitlist
Winner and waitlist class
Update lottery end times and winners
Make sure that waitlist always made in some capacity, or if it is null, handles that
Same with winners
Way to convert time back so can display end times
Fix update button code

What lottery will need: creation/update screen(add multiple campsite, maybe a drop down select of names)
display
A button attached to a campsite to join a lottery

//One lottery retrieval
campsite.lotteryId
getLottery(lotteryId)

User.getlotteries → returns list
For9lottery in list)
getlootery(listspecific Id

## ##Luke FIrst half: 
did backend for user storiesover first half: 
US 01.01.06 As an entrant, I want to join an active lottery from the campsite details screen.
US 01.02.01 As an entrant, I want to join the waiting list for a campsite lottery.
US 01.02.02 As an entrant, I want to leave the waiting list for a campsite lottery.
US 01.13.01 As an entrant, I want to give a rating for a campsite
US 02.01.01 As a campsite owner, I want to register my campsite with the app.
US 02.01.02 As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags.
US 02.01.03 As a campsite owner, I want to update details about my campsite.

US 02.01.04 As a campsite owner, I want to view details of my campsite.
S 02.04.01 As a campsite owner, I want to list my campsite in a lottery for a certain period.

US 02.04.02 As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period.

US 02.04.03 As a campsite owner, I want to set a registration period.

US 02.04.04 As a campsite owner, I want to set a booking period.

US 02.04.05 As a campsite owner, I want to set the number of lottery winners.

US 02.04.06 As a campsite owner, I want to update my campsite lottery listing.

US 02.04.07 As a campsite owner, I want to optionally set a capacity for my lottery waitlist.

US 02.05.01 As a campsite owner, I want the system to automatically draw winners after the registration period ends.
US 02.09.01 As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery.
I also made campsite editing screen and the photocarousel, handling some of image work within app(Sora and Andrew did the uploading of it to firebase)

## Uche:

Minutes of November 3rd meeting:
ui team - Uche, Audrey and Kaito

Our TA mentioned that login is not something that is expected of us and that we the process should be that the user is able to make a campsite if they want to and even if they're an owner they should still be able to enter a lottery of ca of their choice. this led to us rethinking implementation and joining the screens for both user and campsite owner, as they will both be on the same app, all users are now just users with added implementations of owning a campsite or not. 
tasks for the week
1. merge the two screens into one navhost compile page, syntax camping instead of an added syntax camping home
2. add an additional tab for entering a space to manage your campsites and lotteries instead of bombarding ui bottom bar with 3 additional tabs
3. merge everybody current ui screens with camspite owner and user together to make one uniform app
4. make the lottery implementation screen, 
5. lottery details screen
6. lottery view for list of lotteries in one central screen
7. a list of my campsites in one central screen as well
8. Write lottery screens 
9. write app and guidelines
10. write update profile screens
11. write search screens but without filters
12. make sure filters work for the campsites

# katio add what you did down
Uche --
I did 1, 2, 5,3 - 8 

Audrey -- 
I did 10, 11, 12, 7, 3

Zelin -- 
I did 9, worked on the initial campsite list and details screens, connected them to database data, and added UI tests

Nov 17 (Andrew)
Make a button to display people in Waitlist (i think)



## November 17th
minutes

Working on notifications screen, filters screen, QR codes, Reservations, booking process and messaging.

BACKEND TEAM:

UI TEAM:
Working on completing the user stories for search with filters, sending reviews as an entrant, using the calendar, booking a reservation getting notifications as a lottery winner and non winner or waitlist entrant, declining a reservation, sending messages to and fro.

US.01.13.01 - Reviews
US 01.01.03 - Filters
US 01.04.01 - See available dates
US 01.04.02 - Choose dates for reservations
US 02.07.01 - View active reservations
US 01.04.03 - Decline a lottery reservation
US 02.11.01 - Confirm campsite Rules
US 01.06.01 - View active reservations 
US 01.03.01 - View notification for winning
US 01.03.02 - View notification for Losing

Sprint for next week
UCHE - Working on the booking process and reservations - US.01.13.01, US 01.04.01, US 01.04.02, US 01.04.03, US 01.06.01
AUDREY - Working on filter implementations and calender view - US 01.01.03, US 01.04.01, US 01.04.02
Kaito - Working on notifications and messaging screens, Campsite rules and lottery rules. US 02.11.01, US 01.03.01, US 01.03.02

Nov 19(Sora)
Finished QR code generation & QR code scanning inside the app.
Affected User Stories: US 01.12.01, US 02.02.01

Nov 24(Luke)

Campsite delete Lottery delete available for admin and owner

We need rest of admin
UPDATE RESERVATIONDELETION //just change campsite deletion (this is done now)

Owner rejects reservation //Wednesday

//Information for how to call the waitlist table depending if winners have been drawn or not
//Check if initial accepting if yes getLotteryEntries(check lottery repository)
//initialAccepting
//if booking get waitlist and winners
//booking

//completed

//For how to make a campsite be added to a new lottery once it has finished one
//When checking if a cmpste has been added to a lottery, rather than checking rather checking if it has a lotteryID, check if it has a lotteryId, and if it does, run another check to see if that lottery has complete status

//Not a high priority but make campsite rules editable

//Add stuff for feedback as issues in backlog

//Add map as a separate sub issue

MEET WITH ANDREW ABOUT OUT OF APP NOTIFICATION CALLS

MEEETING NEXT WEEK TUESDAY 2:30PM

WRITE BUTTON INSTURCTIONS (JOIN  LOTTERY CAMPSITE)
OK this is for if a user wants to add their lottery to another owner’s lottery. I need a button in the campsite details page that will only display if the campsites lottery has the boolean letOthersJoin == true //I will do the back end for this wed
When this button is clicked, the user clicking it should get a drop down of all their own campsites not currently in a lottery and be able to select which of them they would like to add
Means we will also need a switch or checkbox or smth in lottery creation that sets this to true/false. I am going to add a function under Lottery itself called updateLotteryJoinability(joinable: Boolean): that will allow this value to be set, call this right after creating the lottery object please! (so in the create lottery button or next or whatever on the screen)
/*****
PULL REQUESTS 

CAMPSITE OWNER REJECT RESERVATION AND SEE NOTIFICATIONS //wed hopefully 


Notifications → stored user id who has them: separate collection under campsite owners of their sent notifications…I think


ADD LOTTERY: JOIN CAMPSITE PLUS PREVENT

Skeleton for get user and what that gives, skeleton for delete so //wed

GET past and get current get upcoming for reservations //done see Luke’s most recent pull

LOTTERY AND CAMPSITE NEED USERID/ownerID// Note this will be added right to firebase to prevent having to change get campsite and stuff elsewhere

ADD device id just for admin to see to campsite and lottery
Second review collection

Warning about message polite rules and guidelines for app// THis needs to be added to app rules and guidelines if it does nto already exist

## November 27th, 2026

### Sora
- Worked with Audrey to implement the admin image searching screen (backend connection including deletion, displaying cards, expanded image screen, and page traversal to its owner (user or campsite).
- User stories affected: US 03.03.01, US 03.06.01
