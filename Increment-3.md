# Increment 3:
Introduction 
### Project involves building a gaming application to Propel students on Campus that can be used on an Android phone to encourage propel students to engage with campus life and with their communities along with their course work.
# Objective
### The overall objective is to make use of augmented reality and develop a game that encourages students to engage with campus life and with their communities.
### The specific objectives and features include building an Android app to engage students in On-campus Activities like using library, gym, eating at the cafeteria and few other activities using augmented reality. Students could register their participation in the app for Off-campus activities which may include volunteering, taking the bus, working, applying for jobs.
### The significance of the app is the usage of google maps in augmented reality for  On-campus activities. When the user sign in to the game, his goal for the corresponding day displays on the user’s  screen. When he accepts the challenge, his latitude and longitude coordinates are detected by the application. If the targeted destination coordinates matches with the user’s coordinates, he is eligible for next level.


## Project Source Code : [https://github.com/shruthipinnamwar/CS551-TheFixers/tree/master/source_main/filestack-android-master](https://github.com/shruthipinnamwar/CS551-TheFixers/tree/master/source_main/filestack-android-master)


# Firebase Authentication
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture1.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture2.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture3.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture4.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f1.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f2.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f3.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f4.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f5.PNG)
# Score Dashboard
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture5.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture6.PNG)

# On Campus
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture7.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture8.PNG)
# Off Campus

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture10.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture20.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture21.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture22.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture23.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture24.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture25.PNG)
# Account Settings
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture11.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture12.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture13.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture14.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture15.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture16.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture17.PNG)
# Off Campus Actions node in Firebase
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f6.PNG)

# Location
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture18.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture19.PNG)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture26.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture28.PNG)![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Capture29.PNG)
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f6.PNG)
# Rules for all DB nodes
![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/f10.PNG)

# References: https://app.pluralsight.com/library/courses/android-firebase-database-cloud-storage/table-of-contents

# Bhargavi Reddy Siddipeta, Hemasree Koganti, Sai Priyanka Gurajada

After the student logs in to the application, he has a choice to choose between OnCampus and OffCampus activities. If the student wants to play a quiz, he has to choose the offCampus activity which will take him to the quiz application. The student is provided with different topics /categories to take quiz on. Some of the categories are GK, Math’s, Books etc. On selecting his favorite category he is allowed to answer as many questions he can in a minute. He can play the quiz on any category but one at a time.

After the timer is out, for that particular category score is displayed on the screen with a remark of his performance like Excellent, Average, Poor.  
Student has also the option to look at his overall statistics( score from each category) on all the categories that are available on the quiz. In this way student can know on what topic  they excel and on what topic they need improvement.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/stat1.PNG)

This overall functionality is implemented using SQLite database where in we have created an internal db file for each of the category say Books.db, Maths.db inside an android application. Inside each db file we have created a table which has a set of questions and options. For each database file we have created a respective java file such as Books.java, Maths.java which helps in reading the table content from the db file and return the same to Question.Java file. 

In the Question.java file, all the questions from respective category.java file are displayed to the screen so that student can continue playing the quiz game. Also, the validation for each question if the chosen option is right or wrong is done here. The result variable holds the score for each correct option that the student has chosen. Finally, after the time is out score is returned to Result.java which displays the total score and insight on his performance. Scoreboard.java displays the score in category wise.

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/quiz1%20(1).jpeg)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/quiz1%20(2).jpeg)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/quiz1%20(3).jpeg)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/quiz1%20(4).jpeg)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/Quest_reading.PNG)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/ques_shuffle_code.PNG)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/45031b3b-427d-40d5-9c65-310d6c81e83f.JPG)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/6e04d549-1ab4-4456-8aea-cbce3079369f.JPG)

![](https://github.com/shruthipinnamwar/CS551-TheFixers/blob/master/Documentation/86677e17-3d2b-4edc-980d-37b85a4d7d6d.JPG)





















