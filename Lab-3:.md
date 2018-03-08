# WEB LAB 3
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/Lab3Web)
## Part 1: Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API)

<p>
<b>Defining Problem:</b> The problem was to create an application that would search and display youtube videos using the youtube api.


<b>End Outputs: </b>The designs are all responsive
Search Youtube Bar:

</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/1.png)
<br>

<p>
After typing something in and pressing the search button:
</p>


![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/2.png)
<br>

<p><b>Step by Step Explanation:</b></p>
<p>
<b>Step 1:</b> I started with the html: set up a search bar with a header for the title and applied bootstrap/css to make the website responsive. I displayed the video by using ng-repeat to run through a list of html code created with the angularjs.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/3.png)
<br>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/4.png)
<br>

<p>
<b>Step 2:</b>
Then I set up the angular js app, and controller. I created a basic erase function that clears the search bar after the search button was pressed, then I set up the function to get the youtube videos, which started out getting the input given in the search bar. After the text is taken the function starts out by making sure that the search bar isn’t empty before running function to avoid useless searches. 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/5.png)
<br>


<p>
<b>Step 3:</b>
Then I initialized the handle variable in order to access the youtube api with the search string concatenated with the end of the API link in order to search for the videos.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/6.png)
<br>


<p>
<b>Step 4:</b>
I pass the data gotten from the API with a error handler if there was an error accessing the API.  If access was successful then I go through the length of data the was returned, if the video is not undefined(these videos were taken down/private/not available in country) then I would push the html code and the concatenated youtube link with the video id in order to display the video on the webpage.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/7.png)
<br>


***
## Part 2: Get thetwitter friends list using twitter API (https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview) and visualize them through D3.JS

<p>
<b>Defining Problem:</b> The problem was to use the twitter api to get a list of friends from a user and display them using a D3.JS model.
<b>End Outputs:</b> The designs are all responsive
<br>I used nodejs’s twitter account and the branches are his friends. I only used one because you can go on forever making branches of friends, of friends, of friends:
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/8.png)
<br>

<p>You can move branches:</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/9.png)
<br>

<p>And callapse the branches, zoom in and out, and pan the view:</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/10.png)
<br>

<p><b>Step by Step Explanation:</b> I will not post the css or the html for this section because the code was all from d3.js created by Rob Schmuecker found here “http://bl.ocks.org/robschmuecker/7880033”.</p>
<p><b>Step 1:</b> Along with the d3.js all I had to do was create a json file with nodejs and the twitter api.</p>
<p><b>Step 2:</b> I created the client variable for twitter using my keys, secret, token keys, and token secret to access the twitter API and used screen_name to access a specific twitter user who is nodejs twitter account for this instance.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/11.png)
<br>

<p><b>Step 3:</b>  Then I used a get friends/list to access nodeJS’s twitter friends list which was given in json, and throw an error if there is an error.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/12.png)
<br>

<p><b>Step 4:</b> I initialize the account name and the key, which is used to create the first node, which in this case in “nodejs”. Then I initialized a friendList, which will be fill with the names of the twitter accounts friends by using the for loop. I think the amount of friends pulled from the api were limited, so it did not grab all of them.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/13.png)
<br>


<p><b>Step 5:</b>  Afterwards I used the key and list of friends to create a JSON file. I use JSON.stringify in order to create a string from my list and key in the JSON structure. Then I wrote that string to the treeData.json file. This treeData.json file was put into the d3.js to display the names as a tree.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab3Img/14.png)
<br>