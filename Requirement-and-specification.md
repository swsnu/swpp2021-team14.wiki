# FitVox - Project Requirement and Specification
**By swpp2021 team 14**

## Project Abstract
FitVox is a web service that utilizes TTS and voice recognition to enhance fitness log experience. The original ideas for the major features of FitVox include calendar system for the fitness log, user specific settings, a system to log how fit the user's body became, exercise guides and recommendations, TTS partner to act as a pacemaker and voice recognition system. The calendar system acts as the mainframe for FitVox. There, the user can check the basic log for the exercise session, or set future schedules for next workout sessions. The exercise menu has various functions, from exercise guides to setting exercise sessions, which include a search system for the exercise to be set. The Voice Partner utilizes TTS and voice recognition to create a virtual partner to act as a pacemaker, and an assistant to act through various menus and settings.
##
## Document Revision History
Rev. 1.0 2021-10-16 - initial version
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

#### Feature: User Authentication (Sprint2)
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

#### Feature: Personal workout history(Sprint 5)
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
###

### Logging for specific day

###

### TTS Partner
Feature: Count partner(Sprint 4)

Precondition:

- An exercise list for the day exists

Trigger: The user starts the Voice Partner 

Scenario:

- The TTS system counts the expected workout number, and rests on expected intermission, based on set speed.
- The TTS system can take vocal input commands such as FF, Slow down, and Stop.
- If the exercise list is done, the TTS system can take vocal input and can stop, or loop

Acceptance test:

- Given that user sets an exercise list
- When the user starts the “Voice partner”
- Then the “Count partner” starts counting expected workout number, based on set pace
- When the vocal inputs are entered
- Then the pace can slow down, go faster, or stop.
- When the set exercise list is done
- Then the vocal input to loop the list restarts the count again.

Feature: Vocal exercise list update(Sprint 5)

Precondition: 

- Voice Partner is enabled
- No exercise list for the day exists

Trigger: The user enters the vocal command to modify the exercise list

Scenario:

- The user enters an exercise type, pace, and workout load.
- The input vocal command adds the input to the exercise list

Exceptions:

- The input exercise does not exist
- The input does not specify all the info to save the exercise to the list

Acceptance test

- Given that there is no exercise list present
- When the user says the command for adding an exercise
- Then the exercise should be added correctly
###

## User Interface Requirements
### Login Page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/login.png)

### Main Page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/main_page.png)

#### Main menu in  main page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/main_menu_in_main_page.png)

#### Timeframe Statistics from main page
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/main_page_statistics.png)

### Personal Setting
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/personal_setting.png)

### User Info


#### User information: Body statistics
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/user_information_body_statistics.png)

#### User information: Big 3 statistics
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/user_infromation_big3.png)

### Exercise List
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_list_bodypart.png)

#### Can search with body part
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_list_exercise_type.png)

#### Can search with Exercise Type
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_list_tag.png)

#### Can filter with Tags
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_list_tag_filtering.png)

#### Can filter exercises which are marked as favorite
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_list_favorite.png)

#### Statistics about filtered exercises
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_list_partial_statistics.png)

#### Can add new exercise
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/add_exercise.png)

#### Can add new body part
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/add_exercise_new_bodypart.png)

#### Can add new exercise type
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/add_exercise_new_exercise_type.png)

### Detail Page of Selected Exercise
#### Can add new tag
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/exercise_detail.png)

### Exercise List of Specific Date
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/specific_date.png)
##### 