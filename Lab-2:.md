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
<br>
<p>
<b>Step 4:</b>
Then I created a .ready function that would check if either the topic radio button or the source radio button was checked. Then it would clear the div article by id, and start a forloop that searches the article by title, or by sources. The input of the title or source was then sent to all lowercase and the I used the indexOf function to check if there are any related inputs, if not it would return a -1, therefore I put it not equal to -1 so it would return true if there was an index from the input bar. Then if true I use the prepend method to insert the title, url, image, and publish date onto a panel.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img10.png)
<br>
<p>
<b>Step 5:</b>
 I created the login and registration pages with basic html and css, they are very similar to each other one just has a few less input bars.

</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img11.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img12.png)
<br>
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
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img18.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img19.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img20.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img21.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img22.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img23.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img24.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img25.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img26.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img27.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2Img/img28.png)
<br>
