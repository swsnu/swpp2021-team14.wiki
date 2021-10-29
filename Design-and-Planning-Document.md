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
	* id: Fitvox-Header
		* JSX tag type: h1
		* contains the header for the site
	* id: email-input
		* JSX tag type: input, type: text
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

	

#### Components




## Implementation Plan

## Testing Plan

