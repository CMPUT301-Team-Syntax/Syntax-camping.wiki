# Oct 20-27
## Oct 23
## Uchenna
Firebase libs versions updated by DB team caused some gradle build errors: 
Changed my libs versions for firestore ktx from version 27 to 25.1.4 and kotlin from version  2.6.0  to "2.4.0", put the libs in the gitignore.

Completed:
- Built the barebones app scaffold and a reusable template screen (campsitedetailsscreen). It has a consistent header and footer that stay the same across pages.
- built the bare-bones of the main pages using the template above, all screens currently empty but with visual points that specify the screen has been changed : Search - Reservations - Profile - Settings
- Added navigation functionality between screens.
- Reverted library versions back to match main.
- Marked which screen is currently nonfunctional.
- Shared the scaffold in #ui-design on discord: create a new screen named for your feature, copy and paste the template code first, then add your own content in your section.
- Opened a pull request from my branch (Uchenna) into main.

Next steps:
- build campsite details and summary screens.

## Oct 25
## Uchenna

Changed organization of ui screens and wrote code for campsite summary

- Made a screen package where navigation screens for both campsite owner and campsite exist in root folder
- Made 2 package folders inside of the screens package for UserScreens and OwnerScreens for separation of campsite user and owner files
- Made a campsiteCard composable for an individual campsite summary to be filled in
- Made a campsiteSummary file for the campsite details to hold a list of campsite cards
- Made a rating composable

Next steps:
- finish building campsite details and summary screens.

## Luke

-Worked with Uchenna on making barebones class templates for user, Campsite Owner and Entrant classes
- Made the campsite class and all corresponding functions handling storing campsite values to a campsite and updating them as well
 -Made the Campsite editing screen such that you can call the screen to either create a new campsite or edit an old campsite
- Handled the calling of that screen such that you can do either
- Worked briefly with Andrew to ensure that these new campsites are being saved ot firebase and updated in firebase
- Implemented photo upload such that a campsite owner can upload photos from their phone ot the app to be stored wiht their campsite.

To do:
- work with Sora to ensure that campsites are attached to a campsite owner
- Create the lottery system from the campsite owner side(creation of a lottery, attaching it to a campsite, picking dates
- Create a photo carousel UI
- maybe map implementation? Run by TA
- Write tests for User stories
- update campsite stuff(variables

### Oct 27th

## Sora

# Tasks Done:
- Worked with Andrew to start firebase page and implemented it in the AndroidStudio project
- Made skeletons for three data classes (LotteryEntry, WaitList, Reservation)
- Implemented User superclass
- Implemented Entrant subclass
- Updated MainActivity to automatically detect and create an account using device Id if there were not any yet.

# User stories involved:
- US 01.02.02 - User want to leave the wait list for a campite lottery 
- US 01.02.01 - User want to join the wait list for a campsite lottery 
- US 01.01.06 - User want to join an active lottery
- US 01.06.02 - View a list of my past reservations
- US 01.06.01 - View a list of my active reservations
- US 01.04.03 - Decline a reservation after winning the lottery
- US 01.07.01 - I want to cancel my campsite reservation.

# Todo List (for next week):
- Work with Luke to complete CampsiteOwner subclass.
- Work with Andrew to create subclasses to handle data storage of User and its subclasses in Firestore.
- Work together with everyone to merge class functions and the UI screens (entrant, cammpsite owner) together.


# September 5th

## Sora

## Tasks done:
- Completely integrated User with Firestore. User, EntrantData, and OwnerData is its own collection fields now.
- Made a UserViewModel class that stores the current user's ID and their user object of type User.
- Integrated user's Firestore database to display on profile screen, and made it editable in the update profile screen.
- Wrote tests for User functions (createNewUser, updateUser, fetchUserDetails, getDeviceId, userExistsByDeviceId).
- Integrated campsite images with Firebase Storage.
- Wrote a new function to upload the user's image into firebase and stores it's URL as a Uri of type string.
- Updated the campsite editing screen to implement the add, update, and delete for images.

## User stories involved:
- Update personal information - US 01.07.03
- Add details to a camp site -US 02.01.02
- User want to to see campsite summary information including name, location, minimum occupancy and rating -US 01.01.04
- Register a camp site -US 02.01.01


# November 24

## Luke

Added all of back end for reservation including:
automatic reservation status change from upcoming to current to past
pendingConfirmation object created that allows user to make reservation on lottery win
all of reservation being added to firebase
reservation canccel
reservation rejection
reservation rejection and confirmation as csv,
etc.
Also fixed test cases per TA feedback and did some bug fixing for lottery and cloud funcitons
