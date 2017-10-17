# Hey ya! So you wanna be part of Course Radar dev team? Awesome, let's get you rollin'

## Step 1, Become a collaborator
Since we are using [Google Firebase](https://firebase.google.com/) as our back-end, so you will need to send us your
email to be added as a collaborator.

* Go to our [Github](https://github.com/junjieChen0608/CourseRadar)
* Create a new issue and label it as "On-boarding", set the issue title as 
 your email address that you want to be connected to Firebase
* After we add you as a collaborator, you can then click "GO TO CONSOLE" from
the Firebase homepage to browse our project

## Step 2, Setup development enviroment

* JDK version: 1.8 (Please follow instruction on the Internet to setup JDK for your system)

* Android Studio version: [2.3.3](https://developer.android.com/studio/index.html)

* Android SDK version: 21 (Android 5.0.0) to 26 (Android 8.0)

## Step 3, Clone our project from Github (you don't say!!)
* Choose one of many ways that you like to clone our repo to your dev machine!
* Initially, you will land on "dev" branch once you get our project, quickly switch to the branch that
  your task is involved, you can check that in the issue that you are assigned to.

## Step 4, Load the project to Android Studio
* Android Studio has pretty neat Github integration, definitely check it out! Or if you wanna use the
old-fashioned way, it is all up to you!

## Step 5, Setup Firebase dependency

* **Mac OS X** users please read:

    For some extreme cases, you need to set up Google maven to correctly resolve Firebase dependency
    
    Add **maven { url 'https://maven.google.com' }** to the repositories block in the module-level build.gradle(i.e., Project: CourseRadar)
    ```
        allprojects {
            repositories {
                jcenter()
                maven { url 'https://maven.google.com' }
            }
        }
    ```

* For **all platforms**

    Add the following line to the end of your app-level build.gradle(i.e., Module: app)
  ```
      apply plugin: 'com.google.gms.google-services'
  ```


* After you config Maven(if necessary) and gms google service, you have to setup Firebase for the project in Android Studio.
It needs **Authentication**, **Real-time Database**, and **Storage**.
  1. From the upper-right corner of Android Studio, log in your email account that we granted access to our Firebase 
  2. From top navigation tab of Android Studio, click Tools -> 
  Firebase-> 
  Authentication-> 
  click the drop down item-> 
  click "Connect to Firebase"-> 
  log in with your Google account which is correctly linked to Firebase-> 
  click "Choose an existing Firebase or Google Project"-> 
  choose "CourseRadar"-> 
  click "Connect to Firebase"-> 
  click "sync" 
  3. That's how you configure **Authentication**, now you need to repeat i and ii to setup **Real-time Database** and **Storage**
  
* Other SDKs or OS images

    You might need to update the latest SDK platforms, SDK tools, or Android system images to properly run our app, often times Android Studio will popup suggestions
for you.

## Finally!

Ideally, you can run our app now on your actual Android smartphone, or Android Virtual Devices(AVD) if you don't have
a physical one.
 
* If you run our code on an AVD, make sure you create an AVD that supports Google Play Store package
    
* Click AVD Manager from top toolbar:
![alt-text](https://firebasestorage.googleapis.com/v0/b/courseradar.appspot.com/o/OnBoardingDOC%2Fcreate_avd_1.jpg?alt=media&token=4ed73904-ca7b-4d28-9e97-c6bebbfb039d)

* Create Virtual Devices...:
![alt-text](https://firebasestorage.googleapis.com/v0/b/courseradar.appspot.com/o/OnBoardingDOC%2Fcreate_avd_2.jpg?alt=media&token=f07e9011-7a99-494d-96ab-d7e225323d02)

* Choose either of these two from the device list:

    ![alt-text](https://firebasestorage.googleapis.com/v0/b/courseradar.appspot.com/o/OnBoardingDOC%2Fcreate_avd_3.jpg?alt=media&token=d4b4c7a8-654c-4b1f-8832-106643c3e809)

## Still have questions?
Contact us by leaving issues on our Github! Or contact one of our team member that you cooperate with! Cheers :D