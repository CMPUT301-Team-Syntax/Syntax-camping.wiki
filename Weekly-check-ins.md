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
