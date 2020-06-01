# App Name To Be Determined 
> *[To Be Determined] is an app for health-conscious people who want to monitor their calorie burn based on their daily activity.*

## Scope
Team D4 was formed to produce a prototype mobile app within four weeks.  The app will be focused on health-conscious people who are monitoring their calorie burn based on their daily activity and want guidance for their 'cheat days’. The user will be able to store their name, height, weight, and age on their profile to better determine their target calorie burn along with creating food cheat goals. The app will monitor and record the user’s steps throughout the day and transform the data collected into calories burned. The user may check the app to view their progress and see the types of food the calories could be equated to, or view progress toward their goal. This allows the user to imagine the calories as a ‘currency that can be used to access treats and other luxury food they might not otherwise allow themselves based on their dietary needs and preferences. 

## Project Details

### Assumptions
* User has an Android mobile OS that supports mobile GPS sensor.   
* User mobile device dimensions (width/height of display area) is within established supported dimensions (1440x2960) 
* Application successfully installed using Google Play 
* User is authenticated using standard mobile authentication methods 
* User has completed registration process, including granting any necessary permissions to mobile features like location and agreed to terms of service 
* User is connected to mobile network when using the application 
* Web Service is stable and running using latest standard security authentication 
* V1, user is not sharing data on social platforms 
* V1, only tracking steps walked/run - not other activities like cycling, swimming, etc.  
* V1, not linked to promotion/coupons for local shops/restaurants 
* V1, not linked to other diet applications, like weight watchers 
* User selects profile supported image type, height/width dimensions and size (kb not mb) 
* User inputs valid data, with application doing basic validation, like submitting with no data.  
* User location is in the United States and supported GPS area 
* User will input data using imperial measurement units (lbs. not kilograms) 
* User inputs the calorie bank goal – application doesn’t try to calculate daily intake or record other food choices for the day. It’s not a daily food log 
* User selects a food choice, and application displays number of steps needed. 
* User checks his/her status of cheat food goal of the day  (delete this comment -> We could do notifications if we decide later that we have time and know how to do it) 
* User can only select one cheat food goal for day – attained or not. 
* Food cheat list will be pre-selected sampling of various foods like  cake, ice cream etc.  
* User calorie data, steps and goal will reset daily  
* Food cheat determination will use simple calories burned calculation. (7,000 steps x 0.063 calories per step = 437 calories) This calculation will not consider other factors like elevation or pace running/walking as well as gender 
* Person chooses preferences in the cheat food and is shown options to choose based on calorie burn 

### Requirements
#### Product Requirements
* Main Layout/View:  
  * Guest profile (user name: guest and default image) 
  * Defined profile (User name: from profile and selected/default image) 
  * Both profile types have link to update/create profile 
  * Display daily calorie balance 
* Profile Layout/View  
  * User manually input Name, Age, Height, Weight into form fields 
  * User selects a profile image local device or allows default image (or no image?) 
* Daily Goal Layout/View 
  * User manually input calorie goal balance OR selects cheat food which populates the calorie goal balance 
  * Need a service to retrieve list of cheat foods, based on type, calorie count etc 
* Background process to record the steps with the GPS sensor  
#### Technical Requirements
* Mobile Application Layout built using Kotlin
* Database for profile data storage and food cheat meta data and image
* C# /MVC for Web Service 
* Service stored in Google Cloud? 
#### System Requirements
* System shall present camera option to the user. 
* System shall let user take picture. 
* System shall save the user’s photo to local file system.  
* System shall prompt user to enter information about user’s name, height, weight, age.  
* System shall save the user’s profile information such as name, height, weight, and age to local file system. 
* System shall allow user to review profile photo. 
* System shall allow user to access profile information such as name, height, weight, and age. 
* System shall make an API call which uses user information to retrieve BMI information.
* System shall allow to use user’s data in order to obtain an accurate information from the API. 
#### Out of Scope
* Calorie Cheat Food Progress Report 
  * Displays progress of steps / calories burned associated to selected item 
  * Displays progress of steps / calories burned – if no food selected, show lbs lost? (scope creep) 
  * Need a Service to get the history stored in data storage


### User Stories
* As a user I want to enter valid information such as weight, age, height, and profile picture so I can store this information.
* As a user I want to record my steps (using GPS sensor), so the app can keep track of this information. 
* As a user I want my steps traveled to be used to calculate the calories burned, so they can be counted toward my target calorie burn.
* As a user I want to be able to review my progress, so I want the application to make a service call to store my data. 
* As a user I want to create a cheat food goal which I may attain through by burning calories. 
* As a user I want to receive information on the types of food the calories I burned could be equated to so I can use this information to allow myself to access some treats. 
* As a user I want all my daily information on the steps and calories to be stored, so I can have access to it later if needed.
#### Out of scope:
* As a user I want to register and authenticate my account, so I can use this app. 
* As a registered user I want to change my password, so I can keep my account secured (I am not sure about this one, since we didn’t discuss the way user will be registered to our app). 
* As a user, I want to be able to update my user data at any time.  

### Use Case Scenarios
![Use Case Scenario Diagram](https://i.ibb.co/vjCwLzK/usecase-diagram.jpg)

### List of Steps
1. Launch the app. 
   1. Establish connection to GPS / Accelerometer sensor to run in the background even when app is not in use. 
   2. Interface
      1. Launch screen
	  2. User profile
	     1. Form fields for name, height, weight, age.
		 2. A place for a profile picture, which has a default image until one is selected by the user.
		 3. Establish connection to cheat foods database. 
		 4. Input target cheat food goal, which determines target calorie burn.
	  3. User progress tracking screen, which refreshes upon opening to show any new progress, including updates to increased steps or burned calories.
	     1. Steps walked 
		 2. Calories burned 
		 3. Progress toward goal (progress bar?) 
		 4. Display cheat food earned; possible UI option: outlined image filling up as the user gets closer to their goal?
   3. Track user’s activity with the GPS sensor while app is inactive in order to continue tracking steps.
      1. Calculate calorie burn based off this tracked activity. 
	  2. Update user’s progress when app is active.

### Test Plan
| ID | Step                               | ID | Test                                                                                                  |
|----|------------------------------------|----|-------------------------------------------------------------------------------------------------------|
| 1  | Establish connection to GPS sensor | 1  | Successfully connected                                                                                |
| 2  | Launch app                         | 2  | Ensuring that the app executes all launch activities                                                  |
| 3  | Layout                             | 3  | Ensure that all layout elements are usable and appear as expected                                     |
| 4  | Design launch screen sequence      | 4  | Ensure all necessary info/splash screens displayed during launch.                                     |
| 5  | Store profile info                 | 5  | User data successfully stored.                                                                        |
| 6  | Enter cheat goals                  | 6  | Data successfully entered and stored                                                                  |
| 7  | Determine target calorie burn      | 7  | Establishes connection to cheat food database and determines target calorie burn based on user input. |
| 8  | Track progress                     | 8  | Provide correct calculation of calories according to steps walked.                                    |
| 9  | Display cheat food options         | 9  | Check to see if appropriate cheat goal progress is displayed based on user's progress.                |

### Activity Diagram
![Activity Diagram](https://i.ibb.co/10x9pk7/activity-diagram.jpg)

### Class Diagram
![Class Diagram](https://raw.githubusercontent.com/ValentinkaM/D4/master/WikiResources/ClassDiagram.jpeg)

### Entity Relationship Diagram
![Entity Relationship Diagram](https://raw.githubusercontent.com/ValentinkaM/D4/master/WikiResources/ERDDiagram.jpeg)

### Sequence Diagram
![Sequence Diagram](https://raw.githubusercontent.com/ValentinkaM/D4/master/WikiResources/SequenceDiagram.jpg)

### Class Responsibility Collaborator Diagram
#### User
| First Name <br>Last Name <br>Birthdate <br>Height <br>Weight <br>ProfileImageNamePath <br>Calculate Age <br>Create/Save Profile Image | CheatFood <br>CalorieProgressReport |
|-|-|

#### CalorieProgressReport 
| Day <br>TotalSteps <br>TotalCaloriesBurned <br>Calculate Steps Based on GPS coordinate data <br>Return Daily Report | User <br>Internal API – GPS Sensor <br>External API – Biometric |
|-|-|

#### CheatFood
| Name <br>Calories <br>Provide List of Foods + Calories <br>Save Food(s) selected to track against | User |
|-|-|

#### ReadFromInternalStorage
| Name <br>Calories <br>Provide List of Foods + Calories <br>Save Food(s) selected to track against | User |
|-|-|

#### GPSSensorAPI
| CalculateSteps | User |
|-|-|

#### BioMetricAPI
| CalculateSteps | User |
|-|-|


### Task Object Relationship
| Object | Functions |
|-|-|
| Take Picture | Access camera sensor <br>Take picture <br>Save picture with user’s other local data. |
| User Data | User profile holds their height, weight, birth date, user name and the profile picture. <br>Save data input by the user to the phone’s local storage, accessing local file system. |
| Generate BMI Information | Accesses user data <br>Makes API call to access the BMI information. <br>Uses user data to retrieve accurate information from the API |
| Display Data | User can view a display of the data they input. <br>User can view a display of the data retrieved from the API call. |
| Calculate Calorie Burn (eventually) | Ideally, the information gathered from BMI API would be used to help user determine target calorie burn. |

### State Diagram
![State Diagram](https://github.com/ValentinkaM/D4/blob/master/WikiResources/StateDiagram.jpeg)