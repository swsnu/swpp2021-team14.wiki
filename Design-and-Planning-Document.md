# Design and Planning Document
FitVox  
Design and Planning Documment  
21/10/30,  
Version 1.0

## Document Revision History
Rev. 1.0 2021-10-30 - initial version

## System Architecture
![](https://github.com/swsnu/swpp2021-team14/blob/main/images/SystemArchitecture.png) 

Firstly, our FitVox project will follow the client-server model consists of frontend and backend. Specifically, the frontend will be implemented using React and Redux. The backend will be implemented using Django, and will use MySQL as DB backends. Also, we will use Google TTS service(or may be other TTS tools such as Tactron2) to provide voice partner. Secondly, our FitVox project will follow the MVC paradigm. The details for Model, View, and Controller will be introduced in following sections.

### Model

### View

### Controller

## Design Details
### Frontend Design
#### Containers
##### Login
* Routing: /login
	* Always redirected to this page when the user is not logged in
* Fields
	* id: FitVox-Header
		* JSX tag type: h1
		* contains the header for the site
	* id: email-input
		* JSX tag type: input, type: email
		*  get email input for login
	* id: password-input
		* JSX tag type: input, type: password
		*get password input for login
	* id: login-button
		* JSX tag type: button
		*onClick: onGetLogin
	* id: create-account-button
		* JSX tag type: button
		* onClick: onCreateAccount
	* id: forget-password-button
		* JSX tage type: button
		* onClick: onForgetPassword
* Functions
	* onGetLogin
		* validate the email and password input
		* Alert "Wrong email or Password" if the invalid input is given
		*  If the input is valid, get user info, exercise list per user and workout list per user from the server and store in the Redux store
		* Redirct to /main
	* onCreateAccount
		* redirect to /create_account
	* onForgetPassword
		* redirect to /forget_password
		
##### CreateAccount
* Routing: /create_account
	* Can accessed only when the user is not logged in
	* If the user is logged in, the user will be redirected to /main
* Fields
	* id: new-email-input 
		* JSX tag type: input, type: email
		* get new email that will be used to create account
	* id: new-password-input
		* JSX tag type: input, type: password
		* get new password that will be used to create account
	* id: new-password-check
		* JSX tag type: input, type: password
		* check if the password is same 
	* id: username-input
		* JSX tag type: input, type: text
		* get user name that will be used inside the FitVox application
	* id: create-account-button
		* JSX tag type: button
		* onClick: onCreateAccountHandler
* Functions
	* onCreateAccountHandler
		* check if the email already exists
		* check if the password satisfies the condition
			* should be longer than 6 characters, should include both alphabet and number
		* check if the same password is given for new-password-input and new-password-check
		* if the above conditions are satisfied, post the new user info to the server, and redirect to /login
		* if the above conditions aren't satisfied, alert about which conditions are violated, and stay in the page

##### Logout
* Will appear in every page after the user is logged in
* Fields
	* id: logout-button
		* JSX tag type: button
		* onClick: onGetLogout
* Functions
	* onGetLogout
		* logout the user, and redirect to /login
		
##### ForgetPassword
* Routing: /forget_password
	* Can accessed only when the user is not logged in
	* If the user is logged in, the user will be redirected to /main
* Fields
	* id: email-input
		* JSX tag type: input, type: email
		*  get email input to find password for	
	* id: send-password
		* JSX tag type: button
		* onClick: onSendPassword
* Functions
	* onSendPassword
		* Check the user with email input exists
		* If the user with email input exists, send the password to the given email
		* Else, alert "No user with the given email"
		

	
	


#### Components




## Implementation Plan

## Testing Plan

