# Process book
___
### June 5th 2015
This is the first entry of the process book.

I've decided that I want to keep the user experience as simple as possible. That means: no involved profiles, no messaging possibilities, no events in the future, no events on other locations.
The power of this app is that it is all about right now.

I'm unsure whether people should be able to set a picture for their event or it should be just plain text.

So far I haven't figured out a way to create accounts to enable log ins, nor have I even been able to run my app showing a google maps screen.
Conclusions so far: I've got a long way to go.


### June 8th 2015
Started figuring out how parse works. Turns out they have a tutorial app that is really similar to my intended app. To me, it's good and bad news. The good news is that it will be easier for me to implement, the bad news is that my idea is less original now.

### June 9th 2015
"Congrats! You saved your first object:"
I sure hope this is going to turn out to be an s shaped learning curve.

I wanted to use the location layer and add:
    mMap.setMyLocationEnabled(true);
But couldn't find the instance of the map to put it in. After dissertation with Ben I decided to rebuild the app from scratch, because the way the folders were set up and the way the map was instantiated was unclear to both of us.

### June 10th 2015
Thanks to a patiently helping Joram I've been able to store locations on my Parse database and retrieve them using a query. They are currently logged but in the future I want the map to show each of the events with the corresponding info.

I've started building a material design floating action button (FAB) but up until now this didn't give me errors but it did give me a crashing app.
I used https://developer.android.com/samples/FloatingActionButtonBasic/index.html as an example but was unable to extract it from there, since it needs a minimum sdk of 20 and I want my app to have 9.

### June 11th 2015
Finally got a working FAB button and it looks FABulous! A lot of things were hard for me on the way. The drawable folders for instance are set up wrong when you create a project in android studio (different dpi are children of drawable folder and should be siblings). I had to set up a new type of layout (FrameLayout) to get this all working.

Started working on the CreateEvent activity. Gradle build now sometimes takes almost three minutes. Which is really annoying. Got the following things in CreateEvent so far:
- EditText box for description of activity  with max input of 140 chars and/or 5 lines
- Slider to select duration of event (between 1 and 90 minutes with 5 min incrementer (1,5, 10 etc))
- counter for chars left (not working yet)

### June 12th 2015
All of a sudden my gradle build failed today and I could not understand why. I've changed the way it is called for by making it specific.
    compile fileTree(dir: 'libs', include: 'bolts-android-1.2.0.jar')
It currently looks like this, because the general way of calling (com.parse.bolts etc) was not working.


- Got a partly working charcounter (space resets currently)
- Aight button in CreateEvent activity now sends data to parse, but it currently is dummy data.

### June 13th
- charcounter works
- Data is correctly sent to parse. i.e. activity description, user, location and duration.
- improved material design (primarycolor and primarycolordark are now integrated in systemUI)
- added custom 'current location' button that is very like google maps' own button, to make it feel natural for the user.

### June 14th
- minor upgrades on look and feel

### June 15th
- query function now works
- map only shows 'active' events, and expiry time
This took a very long time to achieve. I tried working with joda-time but I kept getting errors after 2 hours of trying. So I came up with a solution that was using java's own date and time functions.

minor changes:
- custom icon for event used + other icons for buttons
- moved 'current location' button to top right
- changed max length of description to 40, because 140 seemed to long

### June 16th
- Started working on login functionality using Parse
- Worked on a new type of view for events to be displayed in
- Figuring out how to refresh the geopoints every x seconds.

I got nothing to actually work today except for a welcome activity which allows the user to select either 'log in' or 'sign up', which is frustratingly little compared to what I wanted to get done

### June 17th
- Parse login function taken from AnyWall is working! It uses three activities:

1. LoggedInCheck: looks if a user is signed in, shows welcome screen if not and shows mapview if true.
2. LogIn: Allows an existing user to log in
3. SignUp: Allows a user to create an account


- Created a LogOut button, logging the user out and taking him back to the welcome activity
- Marker now shows actual username that is stored along on the parsegeopoint.

### June 18th
- Got a new locationlistener, taken from an answer from stackoverflow (appearently [hundreds of people](http://stackoverflow.com/questions/3145089/what-is-the-simplest-and-most-robust-way-to-get-the-users-current-location-in-a/3145655#3145655) faced the same struggle I went through today.
- When a user has location services turned off and tries to get current location or create an event, he is promp
- Markers now get refreshed every 15 seconds, so that minutes left is displayed correctly.
- Tried to get different users to get a different hue marker, but this is only possible with the defaultmarker which looks really bad.
- Worked on custom marker infowindow but reverted back because I couldn't get it to work... 

### June 19th
- Removed the nice ripple effect from the FAB's to make the app better backward compatible
- "Congrats! You sent your first push notification.", this is huge! I hope that it'll work before the presentations.

###### Outlook for final week
- Will look into using cloudcode for sending notifications when the app is turned off (distance dependent).
- Query only events that are near current user location (look at how anywall has done this)
- What is needed for this app to be backwards compatible to android 2.3 (API 9).
 1. Use @targetAPI to give FAB buttons a layout that uses the ripple effect for example.
 2. Use samsung galaxy s1 to debug for older android versions.
- Look into possibility to get the app in the play store.
- Refactor the hell out of it

### June 20th
- Created launcher icon and push notification icon and implemented them in the app. Took all afternoon but they look sweet!

### June 21st
- Worked on a pushbroadcastreceiver to change color of notification, but thus far it isn't working

### June 22nd
- Checking for version lollipop to make statusbar transparent, making it backward compatible.
- Now showing a progressdialog when a user taps the createEvent button, to keep them patient.

### June 23rd
- Looked at a strange bug with Ben, some strict mode error appeared and my app kept shutting down when running in the background.
- Got no bugs any more since implementing an Application class, which initializes Parse in its oncreate, thereby omitting ever calling a parse function prior to initialization.
- removed pushbroadcastreceiver, as I couldn't get it to work.

### June 24th
- After a long struggle with the Github gods, I reverted back my erronous last edits of yesterday.
- With the help of Jelle I was finally able to implement a function that shows the distance in the push notification.
- Struggled a lot for the so manieth time to try to use google's locationlistener, but I have always failed in implementing it, and also today I have to stick with the MyLocation class.

### June 25th
- Refactored some code,improving efficiency and taking obsolete/double code out.
- User location is now stored on user object and saved to parse as part of the runnable.
- Improved feel, by showing new activities instantly while storing data runs in the background.
- With a good deal of help from Joram I was able to get Parse cloud notifications to be sent from the server, which is really cool but also makes a lot of my previous work on location and distances in the app obsolete.
- Created new pushnotification icon
- tested on samsung galaxy s1 and working!

### June 26th
- final tweaks
- REPORT.md