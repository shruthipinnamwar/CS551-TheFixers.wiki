# Increment 2
# Shruthi Pinnamwar
# Class Id 27
# Team 1-1

# Objective: Implementing Location based maps for the project using Mapbox sdk on Unity
# Description: Showing the user's location on umkc map and tracking his location with the help of MapBox sdk packages in unity and loading it into the scene
## 1.Installed MapBox sdk for Unity
## 2.Signed up for MapBox SDK and Created Access Tokens
## 3. In the Mapbox studio created a custom map "My Map" for our requirements
## 4.Changed the Focus, Road colors, Buildings, Water Bridges, Waterway, Road majors, Minors etc to customized colors
## 5. Installed Mapbox in Unity and dowloaded related packages 
## 6. Installed the custom build map into my unity project 
## 7. Downloaded a 3d model (pikachu as of now) and placed it in the scene
## 8. Added Immediate position with location and Rotate with location scripts to the 3d object
## 9. Deployed the application into an android Device
# Steps:
## 1.Installed MapBox sdk for Unity
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox1.PNG)
## 2.Signed up for MapBox SDK and Created Access Tokens

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox2.PNG)
## 3. In the Mapbox studio created a custom map "My Map" for our requirements
## 4.Changed the Focus, Road colors, Buildings, Water Bridges, Waterway, Road majors, Minors etc to customized colors
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox3.PNG)

## 5. Installed Mapbox in Unity and dowloaded related packages 
## 6. Installed the custom build map into my unity project 
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox4.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox5.PNG)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox6.PNG)
## Downloaded a 3d model (pikachu as of now) and placed it in the scene

## Added Immediate position with location script to the 3d Object

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox7.PNG)
Rotate with location scripts to the 3d object
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox8.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/mapbox9.PNG)

# Result:
# The Image below shows a customized map in an android device which is  zoomed to UMKC campus. The 3D object moves on the map based on his location.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/WhatsApp%20Image%202018-03-09%20at%2011.59.58%20AM.jpeg)

***
***
Name: Bhargavi Siddipeta

Mail Id: bs349@mail.umkc.edu

Class Id : 37

Contribution: on campus-Library Activity, Multiple choice quiz Implementation, Creating Use case Diagram for Library Activity,user stories and unit testing the application

# Library Activity

## Library Activity

This feature is developed using marker based augmented reality.The marker tracking allows the use of a digital image to identify optical squares or markers and gauge their relative orientation to the camera itself.

This activity lets propel students to engage in an on campus activity. For library activity,after logining and choose this option student would be asked to find a particular book in any of the UMKC's libraries. When he finds it and open the app, a 3D avatar with a motion pops up on the book,here book is used as a marker. Depending on the activity he will be alloted score accordingly.

### Steps followed to achieve this goal:

1. Install Unity 3D, vuforia SDK for augmented reality support after registration.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/1.PNG)


2. Create a new project in Unity

3. Import the vuforia package into newly created unity project.

4. On vuforia website, create an app to get a license key.

5. Delete the main camera and add AR camera. Set the above license key to App license key on Vuforia settings.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/3.PNG)

6. On Vuforia,Target manager create a database, add target using an image as a marker,download the database using unity editor and import the same on unity.


![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/2.PNG)


7. Drag and drop Image target as a child of AR camera and set the database,Image market accordingly

8. Use any 3D image of your choice,import it.Add the same under Image target.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/4.PNG)

9. Add animations of your choice to the image.Save the scene.


![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/5.PNG)


10. On Build settings,set the platform to android,add open scenes to build and run.

11. It generates a apk a file,copy it to the android device and check the result or can check it in debug mode on the android device.

## Result:

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/6.png)



![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library%20activity/library.jpg)



Name: Hemasree Koganti

Mail Id: hkt5d@mail.umkc.edu

Class Id : 11

Contribution: Multiple choice quiz Implementation, Creating Use case Diagram for Off campus Activity, Wireframes and mockups, Unit testing of Application

Name: Sai Priyanka Gurajada

Mail Id: sgpyv@mail.umkc.edu

Class Id : 8

Contribution: Multiple choice quiz Implementation, Creating Use case Diagram for Overall project Activity,Unit test cases design,Unit testing of Application


## Multiple Choice Quiz

This feature allows the propel to take multiple choice quiz as part of Off Campus activity from anywhere.After logging in,if the student wants to a take quiz, some bunch of questions from different categories are displayed on the screen, He has to complete the quiz in the given time frame.After the time is out,his total score is displayed on the screen.

### Implementation


1. Create a new application on android studio with an empty activity.

2. Use Relative layout to hold the score.

3. Made changes to the look and feel of the screen in activity_main.xml

4. Placed questions, answer choices and the correct options in an array in a .java file.

5. Multiple methods to return questions,options and the selected option are implemented.

6. Timer is implemented to take the quiz,after the time is out user can no more take any questions.

7. In MainActivity.java score is computed and the end statistics are displayed on the screen



## Use case Design

Overall Activity

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/OverallQuizusecase.png)

Off campus Activity

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/OnlineQuizUsecase.png)

Library Activity

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/oncampus%20library.PNG)

## Wireframe for Offline Activity

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/wireframes.PNG)

## UserStory:

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/UserStory.PNG)


## Implementation Using android code

Created a multiple-choice quiz under Off Campus activity.

STEPS :
1.	Login with credentials
2.	Choose quiz under Off Campus activity.
3.	Choose quiz category and click play button
4.	Select an option for the questions displayed and submit the answer.
5.	Statistical score is displayed after time out.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/QuizPlay.png)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/QuizQuestion.png)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/statistics.png)


OnCampus Library activity:


This activity is performed in library where in the user is asked to search and find a book in the library. If found he needs to open this application to see a 3D avatar moving over the book in Augmented Reality. User must then take a snapshot and submit it. Propel teachers are supposed to validate the image from database and allocate points to the users accordingly.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/library.jpg)




Unit Test Cases:

Login and Registration Unit Test Case
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Login%20and%20registration%20Test%20cases.png)

Off-Campus activity Unit Test Case
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Quiz%20test%20cases.png)

***
