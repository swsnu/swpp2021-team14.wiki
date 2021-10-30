# FitVox - Project Requirement and Specification
**By swpp2021 team 14**

## Project Abstract
FitVox is a web service that utilizes TTS and voice recognition to enhance fitness log experience. The original ideas for the major features of FitVox include calendar system for the fitness log, user specific settings, a system to log how fit the user's body became, exercise guides and recommendations, TTS partner to act as a pacemaker and voice recognition system. The calendar system acts as the mainframe for FitVox. There, the user can check the basic log for the exercise session, or set future schedules for next workout sessions. The exercise menu has various functions, from exercise guides to setting exercise sessions, which include a search system for the exercise to be set. The Voice Partner utilizes TTS and voice recognition to create a virtual partner to act as a pacemaker, and an assistant to act through various menus and settings.
##
## Document Revision History
Rev. 1.0 2021-10-16 - initial version<br/>
Rev. 1.0.1 2021-10-30 - Updated UI and User stories
##

## Customer 
Anyone who is interested in fitness, and want to motivate steady exercise and to trigger muscle growth by logging their everyday workout will be our potential customer. Especially, users who are experiencing difficulties while using current workout log system due to complex usage and who want to customize their own exercise lists for logging will be our target customers. Also, users who want to get aid such as counting repetitions during their everyday workout, and users who do not want to be interrupted mid-exercise by having to log, check break time, and other nuisances during their workout will be our target customers.
##

## Competitive Landscape
Recently, the interest toward fitness and bodybuilding has grown significantly. Therefore, as logging everyday workout is necessary to motivate steady exercise and trigger the  muscle growth, several services to log everyday workout have been released and widely used. BUNN.FIT, RepCount, LIFE AID, Body Calendar are primary services in Korea that provide workout logging. These services enable users to log their every day workout and see their own statistics for weight, volume, and 1RM. Some of the services even provide timers to check break times, or provide useful information about each type of exercises.

However, those preexisting log services have several drawbacks. First, the types of exercises you can log are predetermined, hard to be customized, and are presented in an inconvenient way. Secondly, actions, such as logging or setting/checking the timer during exercise, interrupts the exerciser's flow in exercising.

This is where our FitVox service differentiates from other workout logging services. First, we provide better logging services.  Specifically, we will enable the user to choose their own level and to easily add their own custom exercise to the exercise list. Also we will categorize exercises through various tags that user can edit rather than simply listing them as in current services. This will enable easier search and richer statistics for the exercises. Second, we will provide the voice partner that will help the user during the everyday workout. Based on the pre-written exercise plan or the voice input by the user, the voice partner  will count the repetitions for each set, notify the break time, and automatically log the workout. This will help user to concentrate more on the exercise itself.
##

## User Stories
### Log In

#### Feature: User Authentication (Sprint3)
* Actors: User, not logged-in

* Precondition: User must be not logged in
* Triggers: User inputs ID and Password and clicks “login”
* Scenario:
    *If all inputs are correct, logs in the user
* Exceptions: 
    * The user input does not match any existing account
* Acceptance test
    * GIVEN that the user inputs both the ID and password
    * WHEN the user clicks login
    * THEN logs the user in if correct
    * WHEN given input does not match existing user
    * THEN return error message

#### Feature: Creating user data (Spint2)
* Actors: User, not logged-in
* Precondition: User must be not logged in
* Triggers: User clicks “Create account”
* Scenario:
    * The page displays “Create account” form
    * If user inputs all info and clicks create account, saves the account data to the database
* Exceptions: 
    * The user does not input all the required form
* Acceptance test
    * GIVEN that the user fills all the required form
    * WHEN the user clicks create account
    * THEN the user should see “Account created” message
    * WHEN given input does not have all the required fields filled
    * THEN return error message



### 

### Personal Settings

#### Feature: Setting workout level(Sprint3)
* Actors: User, logged in
* Precondition: User should be logged in
* Triggers: User clicks “Hardness”
* Scenario:
    * Displays the predefined workout level, from novice to expert
    * The user should be able to select one and save the change
* Acceptance test
    * GIVEN that the user selects a workout level
    * WHEN the user selects a different workout level
    * THEN the “Hardness” feature should change
    * THEN if the user checks “Recommended exercise” feature, it should reflect the change, in recommended exercise by exercise level

#### Feature: User information(Sprint 5)
* Actors: User, logged in
* Preconditions: User must be logged in
* Triggers: User clicks “User info”
* Scenario:
    * The page displays the currently input user info (Such as: body weight, body muscle percentage, weight for 3 major workouts, etc.)
    * The user should be able to overwrite the existing info (default: null)
* Acceptance test
    * GIVEN that the user clicks “User info”
    * THEN the user’s information should be displayed
    * WHEN the user inputs updated info
    * THEN the user can check the “User info” again to check updated info

#### Feature: Personal workout history(Sprint 4)
* Actors: User, logged in
* Preconditions: User must be logged in
* Triggers: User clicks “Personal workout history”
* Scenario:
    * The user’s workout statistics are displayed
    * The user can reset the statistics
    * The user can set the timeframe for the statistics to be collected from 
* Acceptance test
    * GIVEN that the user clicks “Personal workout history”
    * THEN the user’s workout statistics are displayed
    * WHEN the user clicks “Reset”
    * THEN the user’s collected statistics are deleted, and displays the default(null)
    * WHEN the user clicks “Set statistics timeframe”
    * THEN the system gets the user input for timeframe(Week, month, year)
    * THEN the data is displayed for the input timeframe


#### Feature: Voice Partner Personalization(Sprint 5)
* Actors: User, logged in
* Preconditions: User must be logged in
* Triggers: The user selects the “Voice Partner Personalization menu”
* Scenario:
    * The user selects a BGM from the PC to be put into the playlist
    * The user selects a TTS voice setting
    * The user selects a voice sample to be synchronized into TTS
* Exceptions:
    * Input file is not an audio file
    * Input sample cannot be extracted from

* Acceptance test
    * GIVEN that the user selects the “Personalization” menu
    * THEN a screen for taking an audio file input should pop up
    * WHEN an audio file is selected
   * WHEN BGM is selected
    * THEN the music playlist should be updated
    * WHEN voice sample is selected
    * THEN the Voice Partner tries to make a working TTS from the sample
     * WHEN the user selects a template voice
    * THEN the Voice Partner sets the TTS to selected template
  


###

### Calendar 
Feature: Calendar mechanics(Sprint 2)

Trigger:

- The user navigates the calendar
- The user clicks a date on calendar

Scenario:

- The user can navigate the calendar to a specific date
- The user can click a date to see the details for the date
- If no workout log exists for that date, displays “No exercise done”

Acceptance test

- Given that user clicks a navigation button(previous, next) on the calendar
- Then calendar changes to the previous, or next month
- When the user clicks a random date on calendar page
- Then the calendar displays the details for the date

Feature: Workout Summary(Sprint 5)

Trigger: The user loads the summary page through various methods in the system

Scenario:

- The page displays the summary for the workout done on that date
- The summary includes the exercises done, and the body parts trained by exercise done

Acceptance test

- Given that the system has the methods to load the summary page
- When the user launches the method to load the page
- Then the summary page loads, displaying the summary for the workout

Feature: Workout statistics(Sprint 5) 

Trigger: The user clicks “Stats” from the calendar

Scenario:

- Displays the workout statistics for a specific timeframe
- The default timeframe is a week from current date
- The user can change the timeframe

Acceptance test:

- Given that the user clicks “Stats”
- Then the stats for timeframe setting are displayed
- When user sets the timeframe for the stats
- Then stats are updated for the timeframe
###

### Exercise List

#### Feature: Categorizing exercises, first with the trained muscle type, then with the general exercise type (Sprint 3) 
* Actors: User, logged in
* Preconditions: User must be logged in, and the user must be in the Exercise List page, or in the page to select the exercise to add on the day's workout
* Triggers:  User clicks the icon of the muscle type, then clicks the icon of the exercise type.
* Scenario:
    * 1. As the icon of muscle type is clicked, the icons of general exercise types that belongs to that muscle type is displayed on the page.
    * 2. User should be able to choose the general exercise type by clicking the icon
    * 3. As a general exercise type icon is clicked, the entries for specific exercise types are displayed on the page.
* Exceptions: 
    * When the user doesn't click any icons for muscle type or exercise types
* Acceptance test
    * GIVEN that the User is on the Exercise List page
    * WHEN the User selects the icon for muscle type 'Chest'
    * THEN the icons for the general exercise types for the chest such as 'Bench Press'  and 'Dip' should appear on the screen
    * WHEN the User selects the icon for 'Bench Press'
    * THEN the entries for the various types of bench presses such as 'Dumbell Press' and 'Flat Bench Press' appear on the screen
    * GIVEN that the User is on the Exercise List page
    * WHEN the User doesn't select any icon for the muscle type
    * THEN the icons for the muscle types should be still displayed on the page
####
#### Feature: Categorizing the exercises using the additional tags (Sprint 3)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the Exercise List page, or in the page to select the exercise to add on the day's workout. The muscle and general exercise type is already selected and corresponding exercise entries are displayed.
* Trigger: User adds the tag in the search bar
* Scenario:
	* 1. The user adds the tag in the search bar
	* 2. Only entries that matches the tag are left on the page
* Exceptions: 
	* The user inputs the tag that matches no exercise in database
* Acceptance Test:
	* GIVEN that the User is on the Exercise List page and selected the muscle type 'Chest' and exercise type 'Bench Press'
	* WHEN the User adds the tag "Barbell" on the search bar
	* THEN only the entries for bench presses using barbell such as inclined bench press, declined bench press, flat bench press should be left on the screen
	
	* GIVEN that the User is on the Exercise List page and selects the muscle type 'Chest' and exercise type 'Bench Press'	
	* WHEN the User adds the tag 'Cable" on the search bar which matches with no candidates
	* THEN none of the exercise entry should remain on the screen
####

#### Feature: Checking the details for selected exercise (Sprint 3)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the Exercise List page.  The muscle and general exercise type is already selected, and some tags are added so that the corresponding exercise entries are displayed.
* Trigger: User clicks one exercise entry
* Scenario:
	* 1. As the user clicks the entry, the user is moved to the detail page for the exercise
	* 2. The Exercise detail page shows the picture that shows the motion of bench press, and the chart indicating selected statistics.
	* 3. You can select the statistic indicated in the chart(1RM or volume, default is volume)
* Acceptance Test:
	* GIVEN that the User is on the Exercise List page and selects the muscle type 'Chest' and exercise type 'Chest Press'
	* WHEN the User clicks the entry for the 'Flat Bench Press'
	* THEN the user should be redirected to the exercise detail page, and should be able to see the chart indicating volumes for the bench press, and be able to see the picture that shows the motion of bench press
	* WHEN the User clicks the 1RM button under the chart
	* THEN the user should be able to see the 1RM record is displayed on the chart
####

#### Feature: Showing integrated statistics for selected exercises (Sprint 3)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the Exercise List page.  The muscle and general exercise type is already selected, and some tags are added so that the corresponding exercise entries are displayed.
* Trigger: The User clicks the "See integrated statistics" button
* Scenario:
	* User can see the selected statistics for selected exercises in the chart
	* User can select different statistics to display together.
* Exception: 
	* The are no exercise entries that match the given condition
* Acceptance Test
	* GIVEN that the User is on the Exercise List page and selects the muscle type 'Chest' and the exercise type 'Bench Press', and adds the tag 'barbel'
	* WHEN the User clicks the button "See integrated statistics"
	* THEN the user should be able to see the charts indicating selected statistics(1RM or volume) for bench press, declined bench press, inclined bench press.
	
	* GIVEN that the User is on the Exercise List page and selects the muscle type 'Chest' and exercise type 'Bench Press'
	* WHEN the User adds the tag 'Cable" on the search bar which matches no candidates
	* THEN none of the exercise entry should be left on the screen, and "See integrated statistics button" should be disabled.
####

#### Feature: Adding new exercise (Sprint 3)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the Exercise List page.  
* Trigger: User clicks the "Add new Exercise" button
* Scenario:
	* The form to give information about new exercise is displayed
	* The user should input exercise name, choose the related muscle types and exercise types, add tags and pictures, and confirm
	* Then, a new exercise entry is created and added to the list.
* Exceptions: User does not fill all areas for the exercise form
* Acceptance Test: 
	* GIVEN that the User is on the Exercise List page
	* WHEN the user hits the button "Add new Exercise", and chooses the muscle type 'Back', general exercise type 'row', and the tag 'band'
	* THEN a new exercise is added to the exercise list and can be searched, logged by selecting icon 'Back', 'Row', and the tag 'band'.

	* GIVEN that the user does not input all the required areas for the new exercise
	* WHEN the user hits the button "Add new Exercise"
	* THENError message should display

#### Feature: Adding new tags for the exercise (Sprint 4)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the detail page for an exercise
* Trigger: the user clicks "Add new tag" button with the tag content
* Scenario
	* A new tag with the tag content submitted is added to the exercise
	* The exercise can be searched using that tag from then
* Acceptance Test: 
	* GIVEN that the User is on the detail page for barbel row 
	* WHEN the user hits the button "Add new tag" and writes the tag "barbel"
	* THEN the barbel row has the new tag "barbel", and the user moves to Exercise List page
	* THEN the barbel row will showed if we select icon 'Back' and 'Row', and add tag the tag barbel
	
#### Feature: Bookmarking exercises (Sprint 4)
* Actors: User logged in
* Preconditions: User must be logged in, user must be in the Exercise list page, and selects the muscle type and exercise types so that the exercise entries are displayed
* Trigger: User clicks the star icon in the exercise entry
* Scenario
	* The star is filled, and the exercise is added to bookmark
	* If we click bookmark button in the exercise list , added exercise will be displayed
* Acceptance Test
	* GIVEN that the User is on the Exercise List page and selected the muscle type 'Chest' and exercise type 'Bench Press'
	* WHEN the user it the star icon on the entry 'Flat Bench Press'
	* THEN the user can see flat bench press added when the user click "See Bookmark" in the exercise list page
#### 

###

### Logging for specific day

#### Feature: Showing the exercise log for the specific day (Sprint 4)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the log page for specific day
* Trigger: User clicks a specific day
* Scenario: 
* When user is redirected to the log page for a specific day by clicking the calendar, the exercise log for that day should be shown
* Acceptance Test: 
* GIVEN that the User in the calendar page
* WHEN the user clicks day 10/16
* THEN the user is redirected to the log page for day 10/16 and the log information is displayed
####

#### Feature: Adding exercise log for the specific day (Sprint 4)
* Preconditions: User must be logged in, user must be in the log page for specific day
* Trigger: User clicks the add button
* Scenario:
	* The list of exercise identical to exercise list page is displayed, except that there is no add new article and show integrated statistics button
	* The user can search the exercise entry in the same way as in the article list page
	* If the user clicks an exercise entry, add the corresponding exercise to the log of the day
	* The user can add sets for each exercise by specifying the weight, repetitions, and break times.
* Acceptance Test
	* GIVEN that the User is in the page for the log of 10/16
	* WHEN the user selects the muscle type 'Chest' and the exercise type 'Bench Press' and clicks the entry 'Flat Bench Press'
	* THEN the exercise 'Flat Bench Press' should be added to the log of 10/16
	* WHEN the user clicks "add set" button and inputs 60kg, 8 repetitions, 2 minute break as additional information
	* THEN the record for the set is added to the log of 10/16
####

#### Feature: Writing memos for the day (Sprint 4)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the log page for specific day
* Trigger: User clicks the memo button
* Scenario
	* A new memo is created
	* User can write the content for the memo
	* The user can check memos later by clicking the memo
* Acceptance Test: 
	* GIVEN that the User in the page for the log of 10/16
	* WHEN the User clicks the memo and writes down "I have some pain on my ankle when I squat"
	* THEN the memo is written and user can check it in the memo tab
####

#### Feature: Recording the body weight, Skeletal Muscle mass, body fat percentage of the day (Sprint 4)
* Actors: User, logged in
* Preconditions: User must be logged in, user must be in the log page for a specific day
* Trigger: User clicks the record condition button
* Scenario:
	* Input form to write body weight, Skeletal Muscle mass, body fat percentage is displayed
	* When the user fills in the form, the record is added to database.
	* User can check the information in the log page, and the user info page.
* Acceptance Test:
	* GIVEN that the User is in the page for the log of 10/16
	* WHEN the User clicks the record condition button and writes 75kg for body weight, 36kg for skeleton muscle mass, and 13% for body fat percentage
	* THEN the corresponding record is shown on the log page, and is added into the statistics in the user info page
####
###

## User Interface Requirements
### Story Board
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/storyboard.png)

### Login Page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Login_page.png)

### Create Account Page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Create_Account.png)

### Forget Password Page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Forget_Password.png)

### Main Page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Main_page.png)

#### Main menu in main page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Main_Menu.png)

#### Timeframe Statistics from main page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Timeframe_Statistics.png)

### Personal Setting
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Personal_Setting.png)

#### Can change hardness with drop-down list
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Personal_Setting(Hardness).png)

### User Info

#### User information: Summary
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/User_Info(Summary).png)

#### User information: Body statistics
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/User_Info(Body_Stats).png)

#### User information: Body statistics toggle graphs
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/User_Info(Body_toggle).png)

#### User information: Big 3 statistics
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/User_Info(Big%203).png)

#### User information: Big 3 statistics toggle graphs
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/User_Info(Big%203_toggle).png)

### Exercise List
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_List(Muscle).png)

#### Can search with body part
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_List(Type).png)

#### Can search with Exercise Type
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_List(Tag).png)

#### Can add search tag by typing and clicking add button
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_List(Type%20Tag).png)

#### Can filter with Tags
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_List(Filter%20with%20Tag).png)

#### Can filter exercises which are marked as favorite
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_List(Favorite).png)

#### Statistics about filtered exercises
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Selected_Stats.png)

#### Can add new exercise
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise.png)

#### Can add new body part
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise(Body).png)

#### Can add new exercise type
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise(Type).png)
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise(New_Type).png)

#### Can add new tags
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise(Type_Tag).png)
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise(Add_Tag).png)

#### Can check as favorite
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Add_Exercise(Favorite).png)

### Detail Page of Selected Exercise
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_Detail.png)

#### Can add new tag
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_Detail(Type%20Tag).png)
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_Detail(Add%20Tag).png)

#### Can delete tag
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_Detail(Delete%20Tag).png)

#### Can switch chart to volume chart
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Exercise_Detail(Volume).png)

### Exercise List of Specific Date
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/Workout_Detail.png)
##### 