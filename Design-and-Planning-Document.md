# Design and Planning Document
FitVox  
Design and Planning Documment  

Version [1.0](https://github.com/swsnu/swpp2021-team14/wiki/Design-and-Planning-Document/4e64c4ad5fef37a15cc8d75c9c2b1fd229aa9521) 10/30/21

Version [2.0](https://github.com/swsnu/swpp2021-team14/wiki/Design-and-Planning-Document/53b975e5fd431f00bb669168e022c67b42d8a5bb) 14/12/21

Version [3.0](https://github.com/swsnu/swpp2021-team14/wiki/Design-and-Planning-Document/f508047bf54c7135a27e3233a8ac4de0e8810e10) 15/12/21

Version [4.0](https://github.com/swsnu/swpp2021-team14/wiki/Design-and-Planning-Document/843e89900d43411cce8afd8f8851ba85d37771bf) 15/12/21


## Members

- Kim Jae-yeon, github id: jaeyeonkim99
- Kim Joo-Hyeong, github id: davekjh
- Park Hong-geun, github id: tonypark7277

## Document Revision History
Rev. 1.0 2021-10-30 - initial version

## System Architecture
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/SystemArchitectureRev.png) 

Firstly, our FitVox project will follow the client-server model of frontend and backend. The frontend will be implemented using React and Redux, and the backend will be implemented using Django, and will use MySQL as DB backends. Also, we will use Google TTS service(or may be other TTS tools such as Tactron2) to provide voice partner. Secondly, our FitVox project will follow the MVC paradigm. The details for Model, View, and Controller will be introduced in the following sections.

### Model
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/ModelRev.png) 

### View
#### Login Page(/login)

![login](https://github.com/swsnu/swpp2021-team14/blob/main/images/LoginRev.png)

- Users can sign in with their account.
- If users click 'Login' button, and given email and password are valid, navigate to main page.
- If users click 'Create Account' button, navigate to create account page.
- If users click 'Forget ID or Password' button, navigate to reset password page.



#### Create Account Page(/create_account)

![create_account](https://github.com/swsnu/swpp2021-team14/blob/main/images/CreateAccountRev.png)

- Let users create their own account with their username, email address and password
- Users should check their password by re-typing their password.
- If users click 'Create Account' button, navigate to login page upon success.



#### Reset Password Page(/reset-password)

![forget_password](https://github.com/swsnu/swpp2021-team14/blob/main/images/ResetPasswordRev.png)

- Users can find their password with email address which users entered for signup.
- After users click 'Reset Password' button, send reset link through email to given email address.



#### Main Page(/main)

![main_page](https://github.com/swsnu/swpp2021-team14/blob/main/images/MainRev.png)

- Users can check their workout summary for each day.
- Users can navigate to the specific month by the implemented calendar.
- Users can move to Workout Detail page by clicking "MOVE" below the calendar.
- If users click 'GET SUMMARY' button, displays the workout summary for the day.



#### Main Menu Sidebar

![main_menu](https://github.com/swsnu/swpp2021-team14/blob/main/images/MMsidebarRev.png)

- Users can open the side Menu with the 'Menu' icon.
- If users click 'Logout' button, log out the user.
- If users click 'Main Page' button, navigate to the main page with the calendar
- If users click 'Personal Setting' button, navigate to the personal setting page.
- If users click 'User Info' button, navigate to the user information page.
- If users click 'Exercise List' button, navigate to the exercise list page.

- If users click the 'Timeframe statics' icon, navigate to the Timeframe statistics page.
- If users click the '?' icon, display help for the main page.



#### Timeframe Statistics(/time_stats)

![timeframe stats](https://github.com/swsnu/swpp2021-team14/blob/main/images/TimeFrameStatsRev.png)

- Users can check statistics of exercises for the given date interval



#### Personal Setting Page(/setting)

![personal_setting](https://github.com/swsnu/swpp2021-team14/blob/main/images/PersonalSettingRev.png)

- Users can check and modify their personal settings such as hardness and break time
- Users can choose hardness of exercise specifically by using a drop-down list.
- Users can input default break timer for general purposes.
- If users click 'Change' button, save the modified settings and adjust those settings in current page.
- If users can go back to main page by clicking 'Back Arrow' button.


#### User Information Page(/userinfo)

##### Summary tab

![User Information](https://github.com/swsnu/swpp2021-team14/blob/main/images/UserInfoSumRev.png)

- Let users can get information such as Bodily status or 1RM info.
- Users can move to 'Body Statistics' tab or 'Big 3' tab by clicking the corresponding buttons.



##### Body Statistics tab

![user information body stats](https://github.com/swsnu/swpp2021-team14/blob/main/images/UserInfoBodyRev.png)

- Let users check changes for the Body statistics such as 'Body weight', 'Skeletal Muscle Mass', and 'Body fat percentage' in a graph log format.


##### Big 3 tab

![user information of big 3](https://github.com/swsnu/swpp2021-team14/blob/main/images/UserInfoBig3Rev.png)

- Let users check graphs for statistics of Big 3, Squat, Deadlift, and Benchpress.
- Users can toggle between volume and one RM.



#### Exercise List Page(/exercise_list)

![Exercise List](https://github.com/swsnu/swpp2021-team14/blob/main/images/MuscleTypeSearchRev.png)

##### General

- This page is also used for the "Add Exercise to Workout" function.
- Users can add new exercises to the personal database.
- Users can choose between the full list of exercises, or bookmarked exercises.


##### Search with muscle type


- From the list of muscles, the user can select which part of the body he/she wants to train.


##### Search with exercise type

![Exercise list type](https://github.com/swsnu/swpp2021-team14/blob/main/images/ExerciseTypeSearchRev.png)

- After selecting the muscle part they want to train, users can select which specific exercise he/she wants to do.



##### Search with tags

![Exercise list tag](https://github.com/swsnu/swpp2021-team14/blob/main/images/TagSearchRev.png)

- Users can search for specific exercises within the applied filter with tags.
- Users can add/remove exercises from the favorite bookmark by clicking 'Favorite' button.
- If users click 'Add tag' button, input tag is added to the search bar and further filters exercises with that tag.
- If users click 'Selected Statistics' button, navigate to selected statistics page.
- If users click a specific exercise, navigate to the clicked exercise detail page.



#### Selected Statistics Page(/exercise_list/stats)

![selected stats](https://github.com/swsnu/swpp2021-team14/blob/main/images/SelectedStatsRev.png)

- Let users get statistics about the exercises which are filtered by searching sequence of exercise list page.



#### Add new Exercise List Page(/exercise_list/add)

![Add Exercise](https://github.com/swsnu/swpp2021-team14/blob/main/images/AddExerciseRev.png)

- Lets users to add their own exercises which are not in the exercise list.
- Users can set custom exercise name.
- Users can choose Body parts that are trained from a drop-down list of body parts
- Users can choose exercise type form a drop-down list of exercises which corresponds to the body part selected above.
- If there are no pre-registered exercise type in the drop-down list, users can register a custom type of exercise.
- Users can add tags for exercise by inputting tags and clicking "Add Tag" button.
- Users can decide whether to register the new exercise as a favorite exercise or not.
- Users can save new exercise by clicking 'Confirm' button after filling boxes.



#### Exercise Detail Page(/exercise_list/:exercise_name)
![Exercise detail](https://github.com/swsnu/swpp2021-team14/blob/main/images/ExerciseDetailRev.png)

- Let users check on information about the selected exercise.
- Users can add new tags or delete tags in this page.
- Users can select whether to view graphs as a graph of 1RM or a graph of Volume.


#### Workout Detail Page(/:yyyymmdd)
![workout detail](https://github.com/swsnu/swpp2021-team14/blob/main/images/WorkoutDetailRev.png)

- Lets users to check workout information of specific date.
- Users can input their current Body Weight, Skeletal Muscle weight and Body Fat Ratio to be tracked for the User Information page.
- Users can add exercises to the workout list for the day.
- From the added exercise for the day, users can add sets for the workout session. Users also can select whether to use voice partner to count for them.
- Users can start voice partner by 'Start Voice Partner' button.


#### Workout Add Page(/:yyyymmdd/add)

![workout add](https://github.com/swsnu/swpp2021-team14/blob/main/images/AddToWorkoutRev.png)
- Let users add new workout to the specific date.
- Uses the same page mechanisms as filtering for the exercise list, but upon finally selecting a specific exercise, adds it to the workout detail page instead of showing the exercise detail page.

### Controller
| view                 | Controller                                                   | Model                                                 |
| -------------------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| Login                | /api/user/:id/<br /><br />GET validation info<br />PUT logged in | User                                                  |
| Create Account       | /api/user/<br /><br />POST new user                          | User                                                  |
| Forget Password      | /api/user/:id/<br /><br />GET user email to send password    | User                                                  |
| Main                 | /api/user/:id/workout_list/<br /><br />GET workout list to display on the calendar | Workout List                                          |
| Timeframe Statistic  | /api/user/:id/statistics/<br /><br />GET statistic for selected timeframe | Statistics                                            |
| Personal Setting     | /api/user/:id/personal_settings/<br /><br />GET personal settings of the user<br />PUT modified personal settings | Personal Setting                                      |
| User Information     | /api/user/:id/statistics/<br /><br />GET statistics for the user | Statistics                                            |
| Exercise List        | /api/user/:id/exercise_list/<br />GET exercise lists for the user<br /><br />/api/user/Id/exercise_list/:exercise_id/<br />PUT bookmark an exercise | Exercise List(Per User)<br />Exercise Entry(Per User) |
| Selected Statistics  | /api/user/:id/exercise_list/:exercise_id/1RMList/<br />/api/user/:id/exercise_list/:exercise_id/volumeList/<br /><br />GET 1RM/volume statistics for the selected exercises | Exercise Entry(Per User)                              |
| Add Exercise List    | /api/user/:id/exercise_list/<br /><br />POST new exercise entry on the exercise list | Exercise List(Per User)                               |
| Exercise Detail Page | /api/user/:id/exercise_list/:exercise_id/<br /><br />GET details about the selected exercise<br />PUT add new tags for the selected exercise | Exercise Entry(Per User)                              |
| Workout Detail Page  | /api/user/:id/workout_list/:workout_id/<br /><br />GET details about the selected workout<br />POST new workout for the selected day | Workout Entry                                         |
| Workout Add Page     | /api/user/:id/workout_list/:workout_id/<br />PUT add new exercise to the workout<br /><br />/api/user/:id/workout_list/<br />POST new workout for the selected day | Workout Entry<br />Workout List                       |

## Design Details
We haven't discussed about deleting entries yet. We will add about deleting entries soon for both frontend design and backend design.
### Frontend Design
#### Containers
##### Login
* Routing: /login
	* Always redirected to this page when the user is not logged in
* Fields
	* id: FitVox-Header
		* JSX tag type: h1
		* Contain the header for the site
	* id: email-input
		* JSX tag type: input, type: email
		*  Get email input for login
	* id: password-input
		* JSX tag type: input, type: password
		* get password input for login
	* id: login-button
		* JSX tag type: button
		* onClick: onGetLogin
	* id: create-account-button
		* JSX tag type: button
		* onClick: onCreateAccount
	* id: forget-password-button
		* JSX tage type: button
		* onClick: onForgetPassword
* Functions
	* onGetLogin
		* Validate the email and password input
		* Alert "Wrong email or Password" if the invalid input is given
		*  If the input is valid, get user info, exercise list per user and workout list per user from the server and store in the Redux store
		* Redirct to /main
	* onCreateAccount
		* Redirect to /create_account
	* onForgetPassword
		* Redirect to /forget_password
		
##### CreateAccount
* Routing: /create_account
	*Accessible only when the user is not logged in
	* If the user is logged in, the user will be redirected to /main
* Fields
	* id: new-email-input 
		* JSX tag type: input, type: email
		* Get new email that will be used to create account
	* id: new-password-input
		* JSX tag type: input, type: password
		* Get new password that will be used to create account
	* id: new-password-check
		* JSX tag type: input, type: password
		* Check if the password is same 
	* id: username-input
		* JSX tag type: input, type: text
		* Get user name that will be used inside the FitVox application
	* id: create-account-button
		* JSX tag type: button
		* onClick: onCreateAccountHandler
* Functions
	* onCreateAccountHandler
		* Check if the email already exists
		* Check if the password satisfies the condition
			* Should be longer than 6 characters, should include both alphabet and number
		* Check if the same password is given for new-password-input and new-password-check
		* If the above conditions are satisfied, post the new user info to the server, and redirect to /login
		* If the above conditions aren't satisfied, alert about which conditions are violated, and stay in the page

##### Logout
* Will appear in every page after the user is logged in
* Fields
	* id: logout-button
		* JSX tag type: button
		* onClick: onGetLogout
* Functions
	* onGetLogout
		* Logout the user, and redirect to /login
		
##### ForgetPassword
* Routing: /forget_password
	* Accessible only when the user is not logged in
	* If the user is logged in, the user will be redirected to /main
* Fields
	* id: email-input
		* JSX tag type: input, type: email
		*  Get email input to find password for	
	* id: send-password
		* JSX tag type: button
		* onClick: onSendPassword
* Functions
	* onSendPassword
		* Check the user with email input exists
		* If the user with email input exists, send the password to the given email
		* Else, alert "No user with the given email"
		
##### PersonalSetting
* Routing: /setting
	* Accessible only when the user is logged in
* Fields
	* id: hardness
	* Dropdown list that shows the hardness level that can be chosen 
		* Show current setting as the default
		* The choosable hardness levels are as follows
			* Home Training: Show exercises for home training
			* Gym Beginner: Show only the basic exercises that can be done in the gym
			* More than Intermediate: Show all exercises that can be done in th egym
	* id: default-break-time
		* JSX tag type: div
		* Show current setting as the default
		* id: min-input
			* JSX tag type: input, type: number
			* Get minute input for the default breaktime
			* Should be integer bigger than 0
		* id: second-input
			* JSX tag type: input, type: number
			* Get second input for the default breaktime
			* Should be integer between 0 and 59 (inclusive)
	* id: voice-partner-setting
		* JSX tag type: div
		* Establish settings for the voice partner
		* Not specified yet.
	* id: change-settings
		* JSX tag type: button
		* onClick: onChangeSetting
* Functions
	* onChangeSetting
		* Stay on the current page(/setting) 
		* Display the changed settings
		* Post the changed settings on the server

##### UserInfo
* Routing: /userinfo
	* Accessible only when the user is logged in
* There are three tabs that can be displayed on this page : Summary / Body Statistics / Big3
* Common Fields
	* id: summary-tab-button
		* JSX tag type: button
		* onClick: show Summary Tab
	* id: bodystats-tab-button
		* JSX-tag-type: button
		* onClick: show Body Statistics Tab
	* id: big3-tab-button
		* JSX tag type: button
		* onClick: show Big3 Tab
	* The button only corresponding to the current tab will be filled
	
* Fields for Summary Tab
	* id: body-information-summary
		* JSX tag type: div, aligned left
		* Show current values for body weight, body fat percentage, skeletatl muscle mass of the user
	* id: big3-summary
		* JSX tag type: div, aligned right
		* Show current weights for Big3 total, Squat, Deadlift, Benchpress of the user
*  Fields for Body Tab
	*id: body-chart
		* Implement using Chart.js
	*id: body-checkbox
		* JSX tag type: input, type: checkbox
		* Show the statistics of the selected entries in the chart
		* Choosable entries: body weight, body fat percentage, skeletal muscle mass
		
*  Fields for Big3 Tab
	*id: big3-chart
		* Implement using Chart.js
	*id: big3-checkbox
		* JSX tag type: input, type: checkbox
		* Show the statistics of the selected entries in the chart
		* Choosable entries: Big3, Squat, Deadlift, Benchpress

##### Main
* Routing: /main
	* Accessible only when the user is logged in
	* Redirect / to /main after the user logged in

* Field
	* Calendar for the current month using the Calendar component
	* id: previous-month-button
		* JSX tag type: button
		* onClick: handleClickPrev
	* id: next-month-button
		* JSX tag type: button
		* onClick: handleClickNext
	*id: timeframe-statstics-button
		* JSX tag type: button
		*onClick: toTimeframeStats
		
* Function
	*  handleClickPrev
		* Update the state of the container that the calendar for the previous month can be rendered
	* handleClickNext
		* Update the state of the container that the calendar for the next month can be rendered
	* toTimeframeStats	
		* Redirect to /time_stats
		
##### TimeframeStatistic
* Routing: /time_stats
	* Accessible only when the user is logged in
* For the selected time frame, show how many sets are done for each body part and how many workouts are done in total. 

*Field
	* id: start-date
		* JSX tag type: input, type: date
		* Show the date of the one week before the current day as the default
	* id: end-date
		* JSX tag type: input, type: date
		* Show the current date as the default
		
##### Exercise List
* Routing: /exercise_list
	*  Accessible only when the user is logged in

* Field
	* id: search-bar
		* JSX tag type: input, type: text
		* Show selected value(muscle type and exercise type) and tags
	* id: search-button
		* JSX tag type: button
		* onClick: onAddTag
	* MuscleTypeIcon
		* Render the MuscleTypeIcon components when first routed to page
	* ExerciseTypeIcon
		* Render the ExerciseTypeIcon components when the muscle type is selected
	* ExerciseEntry
		* Render the ExerciseEntry components when the  muscle type and exercise type are selected
	* id: add-exercise-button
		* JSX tag type: button
		* onClick: onAddExercise
	* id: show-bookmark
		* JSX tag type: input, type: checkbox
		* onChange: onShowBookmark
	*id: show-statistics-button
		* JSX tag type: button
		* Showed when muscle type and exercise type are selected(and maybe some tags are added)
		* onClick: onShowStatistics

* Function
	* onAddTag
		* Add tag so that it can be showed on the search-bar
		* Display ExerciseEntry components corresponding to added tag
	* onAddExercise
		* Redirect to /exercise_list/add_exercise
	*onShowBookMark
		* Show only bookmarked ExerciseEntry components
	* onShowStatistics
		* Redirect to /exercise_list/stats
##### AddExercise
* Routing: /exercise_list/add
	*  Accessible only when the user is logged in

* Field
	* id: exercise-name
		* JSX tag type: input, type: text
		* Get name for the new exercise
	* id: muscle-type
		* JSX tag type: input
		* Want to use dropdown bar
		* Get muscle type for the new exercise
	* id:  exercise-type
		* JSX tag type: input
		* Want to use dropdown bar
			* Last entry for the dropdown bar will be "Add New Exercise"
			* If "Add new Exercise" is selected, input field(type: text) to get the new exercise type will appear below this field
	* id: tag-creation
		*JSX tag type: div
		*id: new-tag-name
			* JSX tag type: input, type: text
			* Get name for the tag
		*id: add-tag-button
			* JSX tag type:  button
			* onClick: onAddTag
	* id: favorite
		* Not specified yet
	* id: picture
		* Not specified yet
	* id: confirm-button
		* JSX tag type: button
		* onClick: onConfirm

* Function
	* onAddTag
		* Add the tag with the given input
		* Display the added tag
	*onConfirm
		* Post the new exercise with given information to the server
	
##### ExerciseDetail
* Routing: /exerciselist/:exercisename
	*  Accessible only when the user is logged in
* Field
	*  id: exercise-image
		* JSX tag type: Not decided yet
		*  Show the image for the exercise if it exists in the DB
	* id: tag-list
		* JSX tag type: div
		* Tag components corresponding to the selected exercise will be rendered
	* id: tag-input
		* JSX tag type: input, type: text
		* Get the name of the tag
	* id: add-tag-button
		* JSX tag type: button
		* Enabled only when there exists some input in the tag-input 
		*onClick: onAddTag
	* id: exercise-statistics
		* JSX tag type: div
		* Will implement chart using Chart.js
		* id: chart-checkbox
			* Show only the selected entries in the chart
				* Choosable entries: 1RM / Volume
				* Only one entry can displayed in the chart
* Function
	* onAddTag
		* Add the tag with the given tag-input, and post it to server
		* Added tag will be shown on the screen
##### WorkOutDetail
* Routing: /:yyyymmdd
	*  Accessible only when the user is logged in
	* Referring the WorkOutDetail of specific day
		* yyyy represents year, mm represents month, dd represents date
* Field
	* id: workout-date
		* JSX tag type: h2
		* Displays the date when the workout is done
	*id: workout-entries
		* JSX tag type: div
		* Render the WorkOutEntry containers corresponding to the date
	*id: add-work-out-button	
		* JSX tag type: button
		*onClick: onAddWorkout
	*id: start-voice-partner-button
		* JSX tag type: button
		*onClick: onStartVoicePartner

* Function
	* onAddWorkout
		* Redirect to /:yyyymmdd/add
	* onStartVoicePartner
		* Not specified yet
		
##### WorkOutEntry
* Field
	* id: exercise-name
		* JSX tag type: h2
		* Display the name of the exercise for the workout
	* id: set-list
		* JSX tag type: div
		* Render Set components corresponding to the specific exercise in the workout
	*  id: add-set-button
		* JSX tag type: button
		* onClick: onAddSet
* Function
	* onAddSet
		* Show the input fields to add weight, repetition, and break time for the new set
		* Add the set to the set-list, and post it to the server
		
##### WorkOutAdd
* Routing: /:yyyyymmdd/add
	*  Accessible only when the user is logged in
* Almost identical to ExerciseList
	* Has the same search mechanism for the exercise using muscle type, exercise type, and tags
	* Does not have add-exercise-button, show-statistics-button
* Field
	* id: add-to-workout
	        * JSX tag type: button
		* onClick: onAddWorkout
* Function
	* onAddWorkout
		* Selected exercise is added to the workout detail, and corresponding information is posted to the server
		
#### Components
##### Calendar
* Renders the calendar of given month

##### MenuButton
* Button that will appear in every page after the user logged in
* Field
	* id: menu-button
		* JSX tag type: button
		* onClick: Show following buttons on the sidebar of the page
			* id: personal-setting-button:  redirect to /setting
			* id: user-info-button: redirect to /userinfo
			* id: exercise-list-button: redirect to /exercise_list
##### BackButton
* Button that will appear in every after the user logged in
* Field
	* id: back-button
		* JSX tag type: button
		* onClick: onBackButton
* Function
	* onBackButton
		* Move back to the page where the user came from
	
##### MuscleTypeIcon
* Shows the image and name of the muscle type
* If clicked, the muscle type should be added to the search bar

##### ExerciseTypeIcon
* Shows the image, name, number of corresponding exercises of the exercise type
* If clicked, the exercise type should be added to the search bar
		
##### ExeciseEntry
* Show the image(if exists), name, tag list of the specific exercise
* Show if the specific exercise is bookmarked
* If clicked, redirect to /exercise_list/:exercise_name


##### Set
* Show the weight, repetition, break time of the set of the exercise done in the workout

### Backend Design
| Model                    | API                                                   | GET                                                          | POST                                                         | PUT                                                          | DELETE |
| ------------------------ | ----------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------ |
| User                     | /api/user/                                            | X                                                            | Create new account                                           | X                                                            | X      |
|                          | /api/user/:id/                                        | Get a specific userinfo when forget a password               | X                                                            | Login, Logout                                                | X      |
| Personal Settings        | /api/user/:id/personal_settings/                      | Get personal settings of a specific user                     | X                                                            | Modified Personal Setting                                    | X      |
| Statistics               | /api/user/:id/statistics/                             | Get statistics of a specific user                            | X                                                            | Update statistics of a specific usesr                        | X      |
| Exercise Entry(Default)  | /api/exercise/                                        | X                                                            | X                                                            | X                                                            | X      |
| Exercise List(Per User)  | /api/user/:id/exercise_list/                          | Get exercise list of a specific user                         | Add new exercise on the exercise list for a specific user    | Modify hardness Setting                                      | X      |
| Exercise Entry(Per User) | /api/user/:id/exercise_list/:exercise_id/             | Get detail for the exercise of a specific user               | X                                                            | Bookmark a specific exercise                                 | X      |
|                          | /api/user/:id/exercise_list/:exercise_id/exerciseTag/ | Get tags for the exercise of a specific user                 | Add new tag for a specific exercise                          | X                                                            | X      |
|                          | /api/user/:id/exercise_list/:exercise_id/1RMList/     | Get 1RM statistics for the exercise of a specific user       | X                                                            | Update statistics based on the new workout                   | X      |
|                          | /api/user/:id/exercise_list/:exercise_id/volumeList/  | Get volume statistics for the exercise of a specific user    | X                                                            | Update statistics based on the new workout                   | X      |
| Workout List             | /api/user/:id/workout_list/                           | Get workout list to display on the calendar of a specific user | Make Workout of a specific user for a new day                | X                                                            | X      |
| Workout Entry            | /api/user/:id/workout_list/:workout_id/               | Get workout detail of a specific user for a specific day     | X                                                            | Add new exercise to a workout of a specific user for a specific day | X      |
|                          | /api/user/:id/workout_list/:workout_id/:set_id/       | Get information about a specific set of a specific workout of a specific user for a specific day | Add new set to a  specific workout of a specific user for a specific day | X                                                            | X      |


## Implementation Plan
| Page             | Feature                                 | Difficulty(1~5) | Sprints | Assignee | Challenges             |
| ---------------- | --------------------------------------- | --------------- | ------- | -------- | ---------------------- |
| Login            | login                                   | 2               | 3       | 김재연   |                        |
| Create Account   | create account                          | 2               | 2       | 김주형   |                        |
| Forget Password  | forget password                         | 4               | 4       | 김주형   | Sending Email          |
| Main Page        | calendar                                | 2               | 2       | 박홍근   |                        |
| Exercise List    | searching engine                        | 4               | 3       | 김재연   |                        |
|                  | categorizing exercises with tag         | 4               | 3       | 김재연   |                        |
|                  | showing selected statistics             | 4               | 3       | 박홍근   | Chart.js               |
| Exercise Detail  | checking details for selected exercises | 3               | 4       | 박홍근   | Chart.js               |
|                  | adding new tags for exercise            | 2               | 4       | 김주형   |                        |
|                  | bookmarking exercise as favorite        | 3               | 4       | 김주형   |                        |
| Personal Setting | setting hardness                        | 3               | 3       | 김주형   |                        |
|                  | setting default break time              | 3               | 3       | 김주형   |                        |
|                  | Voice Partner                           | 5               | 5       | 김재연   | Integrating Google TTS |
| User Information | summary                                 | 2               | 5       | 김주형   |                        |
|                  | body statistics                         | 4               | 5       | 박홍근   | Chart.js               |
|                  | big 3 statistics                        | 4               | 5       | 박홍근   | Chart.js               |
| Workout Detail   | count partner                           | 5               | 4       | 김재연   | Integrating Google TTS |
|                  | add workout                             | 3               | 4       | 김재연   |                        |


## Testing Plan
### Unit Test

We are going to execute unit test for every components, reducers, modules and models whenever we are going to commit codes to github. Expected code coverage percentage is more than 80%

For frontend features such as components, containers, reducers, we are going to use Jest and Enzyme as we learn through homeworks and lab practice sessions.

For backend features(Django) such as modules and models, we are going to use Python Unit Test.

 

### Functional Test

Every API will be tested with Jest, Enzyme(Frontend) and Python Unit Test(Backend). We will mock to replicate interaction between frontend and backend, and to replicate clients and models of django.


### Acceptance  & Integration Test
All user stories will be tested through E2E tests. For E2E tests, we will try to use Nightwatch, but if we failed to get used to Nigthwatch, we will conduct human testing and record the results. 

Also, we will conduct Continuous Integration tests whenever we merge the implementations to the main branch of remote repository. We will use Travis CI and SonarCloud for the Continuous Integration tests.

## Changelog
- V 1.0 : Initial
- V 2.0 : Changes to Voice Partner Design 
- V 3.0 : Changes to the system architecture & Models to reflect final version more accurately
- V 4.0 : Changes to the views to reflect final version more accurately