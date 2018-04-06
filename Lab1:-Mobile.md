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