# WEB LAB 2
## Part 1: Use the BBC API with Ajax!
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/lab2Web)

<p>
<b>Defining Problem:</b> Problem one was to create a webpage that would show topics from the BBC News API, and allow a user to search by topic, by source of news, and build a mock login and registration page. The news panels must also display the headlines, images, timestamp, and a link to the page.


<b>End Outputs: </b>The designs are all responsive
Login Page:
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img1.png)
<br>
<p>
Registration Page:
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img2.png)
<br>
<p>
BBC News These pages can be accessed using the links on the homepage: 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img3.png)
<br>
<p>
You can search by topic:
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img4.png)
<br>
<p>
Each page is also responsive and the panels have the required information
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img5.png)
<br>
<p>
You can also search by source which happens to have the same first panel: 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img6.png)
<br>
<p>
<b>Step by Step Explanation:</b>
<br>
<b>Step 1:</b>
I started with the HTML, which turned out to be very basic. The code just sets up the input bars, two radio buttons, the links to register and login page, and the div for the panels to go. I decided to use bootstrap to help create the UI design. Then I added on additional CSS for the button and the borders for my div panels. 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img7.png)
<br>
<p>
<b>Step 2:</b>
The rest was handled by my javascript code, where I started off with placing the URL of the API and setting it up to be used
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img8.png)
<br>
<p>
<b>Step 3:</b>
When that was done I was ready to create the rest of the code. First I initialized and stored all my data into arrays. 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img9.png)
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img10.png)
<br>
<p>
<b>Step 4:</b>
Then I created a .ready function that would check if either the topic radio button or the source radio button was checked. Then it would clear the div article by id, and start a forloop that searches the article by title, or by sources. The input of the title or source was then sent to all lowercase and the I used the indexOf function to check if there are any related inputs, if not it would return a -1, therefore I put it not equal to -1 so it would return true if there was an index from the input bar. Then if true I use the prepend method to insert the title, url, image, and publish date onto a panel.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img11.png)
<br>
<br>
<p>
<b>Step 5:</b>
 I created the login and registration pages with basic html and css, they are very similar to each other one just has a few less input bars.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img12.png)
<br>
</p>

***
## Problem 2 
<p>
<b>Defining Problem: </b>
Problem two was to create a Tic-Tac-Toe game in Angular JS for at least two places and should be able to fill the blocks in until a player wins the game.
<br>
<b>End Outputs: </b>
The designs are all responsive
</p>



![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img13.png)
<br>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img14.png)
<br>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img15.png)
<br>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img16.png)
<br>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img17.png)
<br>

<p>
<b>Step by Step Explanation:</b>
<br>
<b>Step 1:</b>
I started out by creating the boxes and the button for the tic-tac-toe boards with 9 divs using css for the background color and designing the button, and then a combination for bootstrap and flexbox to position and create a responsive web design.
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img18.png)
<br>
<p>
<b>Step 2:</b>
After setting up the html I went to the javascript. I used angularJS to do the rest of the project. I started in angular with a playerTurn as a Boolean value, display which was an array of 9 empty boxes and is later put into the boxes I created to display the X’s and O’s. Communicate is a string used to communicate with the players and gameover is another Boolean value used to determine when the game is over.
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img19.png)
<br>
<p>
<b>Step 3:</b>
I then put everything into a big if statement that determined if the game is over, then if it was not then there was an if statement that checks the box index that was clicked and if it contains nothing then it will update the box with the correct x or o and the players turn, and communicates with the users. Otherwise it will tell the user that the box is already taken.
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img20.png)

<br>
<p>
<b>Step 4:</b>
Afterwards the board will be checked to see if anyone has won yet by iterating through the array and checking for win conditions
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img21.png)
<br>
<p>
<b>Step 5:</b>
If it was determined that there is a winner it will then check if the winner was X or O and prompt the users accordingly
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img22.png)
<br>
<p>
<b>Step 6:</b>
Afterwards it checks if all the game spots are fill and if there was no winner it is a Cat game
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img23.png)
<br>
<p>
<b>Step 7:</b>
Then the reset function was made for the button and all it had to do was reinitialize the first 4 values to start a new game 
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img24.png)
<br>
<p>
<b>Step 8:</b>
The ng-app function was put into the html tag and I used a big container for the controller. All the functions were called using ng-click, and everything was displayed in the divs using {{}}.
<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img25.png)
<br>
<p>
<b></b>

<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img26.png)
<br>
<p>
<b></b>

<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img27.png)
<br>
<p>
<b></b>

<p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img28.png)
<br>
