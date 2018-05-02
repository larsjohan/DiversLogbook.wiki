# Implementation of functionality

This section explains the implemented functionality in more detail.

## Profile
This page shows the information about the logged in user. When the user is logged in with a Google-account, the picture linked to the account should be displayed together with some other information linked to their account. This includes Email, phone etc. (If there is any, of course).

## New plan

Linn-Hege dealt mostly with this functionality. It was challenging and time consuming to manage all the form data. Only the first part of the planning event consisted of 18 input fields where 17 of them were obligatory. In addition, two of the input fields also had checkboxes associated with them. Moreover, it was in this issue that the DiveLog class was defined.

An especially challenging aspect of this was defining how the user chose his/hers security stops. This could be just one, or very many if the diver is more experienced. For this reason we chose to give this field a button which led to an activity where the user could define the security stops. When the user was finished (s)he would click the finish button and come back to the planning process.

Another aspect we though was quite challenging to begin with was how the user would choose valid users as dive buddy and surface guard. The same problem was with how the user could choose a valid location. The problem was easily solved when the AutoCompleteTextView was discovered.

Furthermore, some time was also spent on defining inutitive icons for several of the input fields. We wanted to make sure the user knew when their input was valid or not even before they pressed the "create plan" button. We added dynamic icons for the choosing of dive buddy, surface guard, location and security stops.

Something else to manage was the completion of a dive log. After the user had created the plan, the user also needed to log additional information after the actual dive. This was solved by making the PlanFragment look for unfinished logs in the database for the logged in user. If the application found an unfinished log, the FinishPlanActivity started up. This activity told the user to inform about current in the water, the actual dive depth, the tank pressure and notes if the diver had something else to report.

Moreover, these updates would have to be syncroniced with the database the group used in Firebase. This was solved by using the observer pattern. This is discussed in more detail in the section about the database.

## Manage divers
Lars Johan Nybø made this functionality. Unfortunately, it was not completely finished, due to time constraints. 
This tab is mainly used when the users role is a 'dive guard'. When this tab is opened, all divers that has planned a dive with this person as a dive-guard, will show up, and the user is presented with the options to start the timer for each diver. When the timer is started, a live countdown for that diver is started, and the start-button is converted to a stop-button. 

When the stop-button is pressed, the user is presented with a dialog asking to confirm that the he/she wants to stop the timer (and thus finishing the dive) and push the time-information to the database.

Unfortunately, there is a bug with the database-listeners (they are not firing when they should), so that the information is not updated in the database, but the values are calculated.

## Log history
This task was assigned to Jaran. The task involved primarily calculating data and structuring a display for the User Interface. There is a total of 22 fields that is output on the screen. Most of the time was used in figuring out a way to display all this information in a structured and systematic way and calculating the various outputs. 

The Log tab is primarily a Fragment and in this fragment (the LogFragment.java file) the code is mostly about editing the layout; adding a ListView, using a custom ListViewAdapter, adding onClick functionality to the ListView and retrieving the dive logs from the database so they could be displayed in the list.

DisplayLogActivity.java is the file in which most time has been spent. Here all the non static text displayed is set programatically. It's in this file all the calculations happen; Saturation, actual dive time and used tank pressure is calculated. Saturation is clearly the most complex calculation as this involves dive table (using PADI_METRIC currently) and using previous dives' saturation in the calculation of new ones. There is a function getPreviousDiveSaturation that gets previous dives' saturation recursively while the previous dive is less than 24 hours ago.


## Settings
We are using the Android PreferenceFragment for Settings in the application. This fragment is opened from the toolbar and should thus be accessible from any screen in the application with the exception of modals. 
The PreferenceFragment updates the preferences automatically when a new preference is set or selected. We also specify that the default preferences set in preferences.xml is set for the user when the app is first opened - so the preferences should in theory never be empty. The preferences in the SettingsFragment is as follows:
* Language
* Measurement Units
* Dive start number
* Rescue buffer time
* Dive table
* Log out

## Database
Lars Johan worked a lot on the implementation of the Database. The application uses a Firebase RealtimeDatabase as backend, and this is implemented using an abstract class: "Database.java", where all the functionality for database interaction is defined. All members and functions in this class has been defined as static, so that the database is accessible from anywhere in the application.

## Tests
The creation of a new DiveLog didn't really need any particular testing, but we added some anyway.

### DisplayLogActivity
This file has not been tested. This is due to errors we encountered when we attempted to Mock and test an abstract class using Mockito. After a lot of googling and looking at Stackoverflow, we realized that we could not find any solution to mocking abstract classes with the version of Mockito we were using, but we found that it could be done easily with the newest version of Mockito. So we tried to change to the newest version and the test ran without any issues, however.. We learned that the Whitebox we used for almost every other test now failed due to it being deprecated in the new version. Therefore, we made the decision to continue using the older version and exclude the test for this file. The method we primarily were testing was getPreviousDiveSaturation due to the complexity this method involves. Because of the lack of test for this method we explain the thought-process of the test here:
1. Create a list of 3 new DiveLog's and set their timeSinceLastDive to be hours: 25, 5, 0 (current dive). And also adding the other necessary data needed to calculate Saturation: actualDepth, actualDiveTime.
2. Then create an instance of DiveTable using a specific table. (Ex: PADI_METRIC).
3. Then assert saturation result equal to a value we calculated by hand using a real life dive table and the same values for actual depth and actual dive time.