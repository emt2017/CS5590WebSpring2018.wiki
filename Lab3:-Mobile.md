# MOBILE LAB 3
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/MobileLab3)
## Part 1:
The project description was changed after I had already finished the project, so this was created based on the original project description. A screen shot of the original project description can be found at the end of the report. 
<br>

This project was done individually.

<p>
<b>Defining Problem:</b> Create an android app that incorporates speech to text, text to speech, and SQLite. The app should have options for android programming, deep learning, python, and web. The app should allow the user to edit the definition of these four subjects by speech to text. The user should also be able to listen to the definition of the with text to speech, and everything should be stored using SQLite.

<b>End Outputs: </b>Here is a video of the output of the app. All of the information displayed on the application is saved in the SQLite database.

**Project Video:** https://www.youtube.com/watch?v=_HDpsWy7f54&feature=youtu.be 
</p>

***

<b>Step by Step Explanation:</b> I will only post the java code here because the xml is self-explanatory, and it is demonstrated through the pictures. I used the previous code from ICP 5 and ICP 6 to start the project.

<b>Step 1: </b> Since the previous description said to only have the four-options android programming, deep learning, python, and web I went ahead and saved them in the database and made it impossible for the user to add or delete items in the database. This feature can be re-added into the code by uncommenting the correct code.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/1.png)
<br>

Uncomment to re-add add button.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/2.png)
<br>

<b>Step 2: </b> Then I created the functions for the edit button and the done button. When the done button is pressed it will finish the activity and go back to the main screen. When the edit button is pressed it will start the speech to text function and then take the input of the speech to text from the SQLite database and set the onscreen definition to the definition for the specific subject.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/3.png)
<br>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/4.png)

<b>Step 3: </b> This is the function called when the edit button is pressed to start the google speech to text activity.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/5.png)
<br>

<b>Step 4: </b>This code is activated after the speech to text intent is finished listening to the user and it saves the spoken definition to the SQLite database.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/6.png)
<br>

<b>Step 5: </b>This code will use the cursor to iterate through the SQLite database created earlier to display the four subjects. When one of the items are clicked then the user will be sent to the new activity that was covered in the previous three steps.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/7.png)
<br>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/8.png)
<br>

***

# ORIGINAL ASSIGNMENT 

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/mobilelab3img/9.png)
<br>
