# MOBILE LAB 1
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/Lab1Mobile)
## Part 1:

<p>
<b>Defining Problem:</b> Create an android app that signs a user in. The application should contain a page with Sign In, Sign Up, Sign with Google/Twitter/Facebook, and manual login options. After user is sign in they should be taken to their profile (index page) with setting, homepage, and help options. The setting and help functions should “look” interactive.


<b>End Outputs: </b>This is the Login page that contains every option the user can use to log in.

</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/1.png)
<br>

***

<p>
When the Sign Up! Button is clicked the user will be sent to this page, where they can enter their email/username, password, confirm password. Then their information will be sent to the homepage so they can log in using their new name and password
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/2.png)
<br>

***

<p>
For this demonstration I got creative and used “asdf” for both the username and password.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/3.png)
<br>

***

<p>
When the submit button is click the user will be sent back to the main login page, and their new information, so they can now login by using their new username and password, which will take them to the Index page assuming they typed in the correct information, or the user information is correct for the google/twitter sign in.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/4.png)
<br>

***

<p>
This is the home/index page for the user. It has options for logout, help, and settings. When the logout button is pressed the user will be redirected to the Sign In! page. 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/5.png)
<br>

***

<p>
When help is clicked the user will be directed to a page that will detect problems until they close the application or press the home button to return to the index/home page. This part of the app is superior to the Windows help function because it provides the same function, however it is a lot more efficient. I’m amazed I haven’t been hired by Microsoft for such a simple and elegant solution.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/6.png)
<br>

***

<p>
If the user presses the settings button on the homepage they will be directed to the settings page, which includes a home button that takes the users back to the index/home page and checkboxes to make the settings activity “look more interactive and better.”
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/7.png)
<br>

***

<p>
Example of how it looks when I use the Google sign in function, the emulator I am using crashes when I try to use google to sign in, so I have no accounts attached to it. The google sign in works on the android tablet, and shows the users attached to the account. When user successfully signs into they are directed to the home/index page. The twitter app does the same thing but was not able to test it on the tablet as there is not a twitter app on the tablet, and the tablet will not connect to the internet, which is why I have both google and twitter sign in buttons on here.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/8.png)
<br>

<p>
The recover button does not actually do anything because it was said in class that it was not required for this assignment. I was planning on using the google email to send the user the password they stored in my ArrayList after they put in their username.
</p>

***

<b>Step by Step Explanation:</b> I will only post the java code here because the xml is self-explanatory, and it is demonstrated through the pictures.

<b>Step 1: MainActivity.java: </b>Throughout the report the code circled in green is related to the google button, everything in cyan is related to the twitter button, and plain code is I wrote. The twitter code sets up the login button for twitter when the activity is created and when the twitter button is pressed it executes the code inside of it. The google code sets up a listener that authenticates accounts in my firebase.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/9.png)
<br>

<p>The rest of the onCreate code, a listener is set up for the google sign in button and I believe it’s responsible for the pop up that asks, which account  the user would like to use. </p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/10.png)
<br>

<p>The google part adds the mAuthListener and is used in a later function. The Twitter code starts the intent for the new activity when the twitter button is clicked. This will bring the user to the Homepage if authentication was successful. The last part is my own code for the Sign Up button. This code starts a new activity and directs the user to the Sign up page where the user puts their name/password/confirm password.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/11.png)
<br>

<p>The onSignInClick function takes information from the SignUp page by using intents to send an arrayList of the users information since we havn’t learned how to use databases for android studios yet. After receiving the information it will check the username and password given by the user to see if it matches the sign up data and if it does it will take the user to the Index/Homepage using an intent and opening a new activity. This function is activated when the signin button is clicked.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/12.png)
<br>

<p>This is the rest of the google code that allows google to authenticate the user before directing it to the googlehomepage.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/13.png)
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/14.png)
<br>

<b>Step 2: googlehomepage.java:</b> The next file is the google homepage file where I created a logout button for google, so it signs the user out of their account and takes them back to the homepage. The onHelpGoogle, and onSettingsGoogle functions make an intent and starts new activities to got to the help page, or the settings page when the buttons are clicked. 
<b>HomePage.java:</b> The homepage is its separate page with separate logout function for the app specific for people who used the manual sign up for their sign in. And I will not post it because it’s an exact copy of the googlehomepage, but without the google logout information.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/15.png)
<br>

<b>Step 3: Help.java and Settings.java:</b> I’m also posting one code for these two because they are exactly the same besides having different buttons. When the help or settings buttons are pressed they will go to these pages. They have no java on them besides home buttons to redirect the user back to the home page.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/16.png)
<br>

<b>Step 4:SignUp.java:</b> Originally the newUser.java was going to be used in order to construct json of the new user, but obviously we havn’t done anything with databases yet, so I ended up just using a simple ArrayList and sending that information to the MainActivity to check for the username and password of the new user.  This code will take the information the user enters into the email/password/confirm password input bars and then if the password and confirm password match it will store the username and passwords into an ArrayList of String and send the information to the MainActivity through an intent, and then redirect the user to the MainActivity when the submit button is clicked.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab4Img/17.png)
<br>
