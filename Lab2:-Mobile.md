# MOBILE LAB 2
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/Lab1Mobile)
## Part 1:

<p>
<b>Defining Problem:</b> Create an android app that starts counting the number of steps the user takes after pressing the start button using the accelerometer on the android phone. When the user presses the stop button the app should stop counting the steps.

<b>End Outputs: </b>This is how the app starts out
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/1.png)
<br>

***

<p>
When the start count button is pressed and the phone is shaken then the step count is increased. When the stop count button is pressed then the steps stop being counted and the step count stays the same.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/2.png)
<br>

***

<b>Step by Step Explanation:</b> I will only post the java code here because the xml is self-explanatory, and it is demonstrated through the pictures.

<b>Step 1: The comments clearly explain what the code does already. The sensor used to detect the step count is the accelerometer in the phone.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/3.png)
<br>

<b>Step 2: googlehomepage.java:</b> These two listeners listen for the start button and stop button to be clicked if the start button is clicked it reinitializes the number of steps and listens for the sensor and when detected increases the number of steps displayed on the textview. When the stop button is pressed it stops listening to the sensor. 
<b>HomePage.java:</b> The homepage is its separate page with separate logout function for the app specific for people who used the manual sign up for their sign in. And I will not post it because it’s an exact copy of the googlehomepage, but without the google logout information.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/4.png)
<br>

<b>Step 3: If the accelerometer is sensed then update the accelerometer. When step is called then it increased the step count and displays it onto the screen when stepListener is detected. The remaining Java files were unchanged, so I will not explain them.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/5.png)
<br>
