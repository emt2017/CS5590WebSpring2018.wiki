# Welcome to the CS5590WebSpring2018 wiki!
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/Lab1Web)

<p><b>Defining Problem:</b> The problem was to create a responsive webpage where a student could choose the education level, semester, and career options of their desired courses and enroll. After clicking the photo of the class or the enroll button they get redirected to a registration page that confirms they want to enroll in the class. The registration page shows total seats, remaining seats, and the number of students currently enrolled. When the student presses the confirmation button the page should be updated.</p>
<p>
<b>End Outputs: </b>
This is the starting page where the students can use the options on the side to search for their desired courses. The education Level and Semester only allow the student to choose one option because you cannot be enrolled in those two at the same time. The Career Options were left open for multiple options because there may be students that want to be both an electrical engineer and computer scientist.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img1.png)
<br>
<p>When the screen goes to small the class options, photos, and panels are dynamically changed with the screen size.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img2.png)
<br>
<p>Each class is represented in its own individual panel showing the semester and education level, so the student can differentiate between the same classes in different semester/levels of education. It includes a photo and enroll button that redirect to the registration page upon being clicked. Then there are the remaining requirements including the review and course information.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img3.png)
<br>
<p>As previously mentioned when the enrollment button or the class photo is clicked the student will be sent to the registration page. Which will give a notice of success after pressing the confirm registration button.</p>
![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img4.png)
<br>
<p>Afterwards the seats available and currently enrolled students will be updated to show the current results.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img5.png)
<br>
<p>If the student tries to enroll in the course again then they will be met with another message that confirms that they have already been enrolled in the course.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img6.png)
<br>
<p>If the room happens to be currently full then there will be an output message informing the student that the class is full.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img7.png)
<br>
<p>These pages are also dynamic: </p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img8.png)
<br>
<p><b>Step by Step Explanation of my process:</b> I created the website in order of the listed requirements.</p>
<p>
<b>Step 1:</b> The first step in my process was deciding what to use for the student to choose their class options. I wound up using radio buttons because I assumed the student would only want to enroll for their current semester, and the graduates would not want their classes mixed up with the BS, so radio buttons would allow the user to only select one option to avoid confusion. I approached the career options differently because some people would have double majors, or a major and minor. For the career options I used check boxes because they would allow the user to easily choose multiple classes and they are also well known for allowing users to choose multiple choices. I then set defaults to allow the user to understand how the choices worked. I set the defaults to BS degree, Spring, and then checked all the courses to let the user know that they may only choose one option for the semester and education level, but as many options for their career choices. Each one of these buttons connected to a JavaScript function called changeClass() via onclick event, which will allow the related class panels to appear and the unrelated class panels to disappear when the options are checked or unchecked.</p>
<p>
Code Snippet of options:
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img9.png)
<br>
<p><b>Step 2:</b> This form is inside of a row div and part of a column so that it will be at the side of the class panels while the page is large, medium, and small. When the screen size changes to extra small the options are changed to be at the top of the page, which makes the page dynamic. I chose container-fluid to make the transitions smoother.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img10.png)
<br>
<p><b>Step 3:</b> My next step was to create class panels because it would allow me to make the panels appear and disappear using the bootstrap class ‘hidden’ and ‘show’ while making the classes show in an organized manner.  I created one class panel and that was the template for the remaining 17 panels. Each class panel has a border made from css that separates each class. The panels all have enroll buttons and photos, which allow the user to click on, so they can be redirected to the registration page. I had to use no-padding to get rid of the bootstrap default spaces on images.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img11.png)
<br>
<p>Here is the code snippet of one panel that was used as a template for the remaining class panels. The images had the bootstrap class “img-responsive” added to them to make them more responsive. The course information changes size when the screen is changed to sm or xs, so that it goes under the class options and takes up 100% of the width. The review takes up 100% of the screen width for every screen size. </p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img12.png)
<br>
<p><b>Step 4:</b> After getting the first html/css page completed the next step was to use javascript to change the classes of the panels from hidden to show and vice versa based on the options the student chooses. At the beginning of the change class function I initialize the panels, so that all of them show every time the buttons are clicked. </p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img13.png)
<br>
<p>After that I used basic if else statements that check the user input using getElementsById to change the classes accordingly. A quick example. If the BS option is checked then the code hides all the Graduate courses and then moves on to see which semester was chosen. Let’s assume it chooses spring, then it would hide the fall and summer course panels, which would only show spring courses on the page. It then goes through the career options and shows or hides them based on what is checked. This code is the same for all of the seasons with minor edits, and the GS is a direct copy paste of the BS, but with minor edits to the elementId’s to reflect the Graduate courses.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img14.png)
<br>
<p>After the function I have a three liner that will run the above function when the page loads to initialize the options.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img15.png)
<br>
<p><b>Step 5:</b> My next step was to create the registration page that shows the available seats, current number of students, and total seats which updates when the student confirms they want to enroll in the course. I made the page dynamic by including the bootstrap container, row, and column classes. And basic html and css from the previous html page to make the class panels consistent with the index page. The css, html, and javascript on this page were done in the same file due to the simplicity of the page/code.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img16.png)
<br>
<p><b>Step 6:</b> The final step was creating the javascript for the registration page so that the page will update the enrollment status after the student presses the confirm enrollment button.   I created global variables to save the seats, user confirmation, and currently enrolled students.  If the available seats are not 0 then it allows the student to enroll. If the student enrolls x is changed to 1 and the available seats and currently enrolled numbers are updated. The x tells the code whether the student has already enrolled or not. If the student tried to press the enrollment button a second time they will be prompted with a message confirming that they have already been enrolled into the class. If the available seats are 0 it will let the student know that the class is full.</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab1Img/Lab1img17.png)
<br>