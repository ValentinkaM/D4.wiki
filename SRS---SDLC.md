# App Name To Be Determined 
> *[To Be Determined] is an app for health-conscious people who want to monitor their calorie burn based on their daily activity.*

## Scope
Team D4 was formed to produce a prototype mobile app within four weeks.  The app will be focused on health-conscious people who are monitoring their calorie burn based on their daily activity and want guidance for their 'cheat days’. The user will be able to store their name, height, weight, and age on their profile to better determine their target calorie burn along with creating food cheat goals. The app will monitor and record the user’s steps throughout the day and transform the data collected into calories burned. The user may check the app to view their progress and see the types of food the calories could be equated to, or view progress toward their goal. This allows the user to imagine the calories as a ‘currency that can be used to access treats and other luxury food they might not otherwise allow themselves based on their dietary needs and preferences. 

## Project Details

### Assumptions
* User has an Android mobile OS that supports mobile GPS sensor.   
* User mobile device dimensions (height/width of display) is within established supported dimensions.  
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
* User will input data using imperial measurement units (lbs not killograms) 
* User inputs the calorie bank goal – application doesn’t try to calculate daily intake or record other food choices for the day. It’s not a daily food log 
* User selects a food choice, and application displays number of steps needed. 
* User checks his/her status of cheat food goal of the day  (delete this comment -> We could do notifications if we decide later that we have time and know how to do it) 
* User can only select one cheat food goal for day – attained or not. 
* Food cheat list will be pre-selected sampling of various foods like  cake, ice cream etc.  
* User calorie data, steps and goal persist over time, or reset each day?  
* Food cheat determination will use simple calories burned calculation. (7,000 steps x 0.063 calories per step = 437 calories) This calculation will not consider other factors like elevation or pace running/walking as well as gender 
* Person chooses preferences in the cheat food and is shown options to choose based on calorie burn 

### Requirements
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
* Calorie Cheat Food Progress Report 
  * Displays progress of steps / calories burned associated to selected item 
  * Displays progress of steps / calories burned – if no food selected, show lbs lost? (scope creep) 
  * Need a Service to get the history stored in datastorage 
* Background process to record the steps with the GPS sensor  
* Mobile Application Layout built using Kotlin
* Mongo DB For profile data storage and food cheat meta data and image
* C# /MVC for Web Service 
* Service stored in Google Cloud? 

### User Stories
[Waiting for finalized/approved list]
#### Out of scope:

### Use Case Scenarios
[Diagram here]

### List of Steps
[Waiting for finalized/approved list]

### Test Plan
[Waiting for table to be approved]

### Activity Diagram
[Diagram here]
