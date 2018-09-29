# ICP 6 - Login & Register page using Ionic framework


_Class Id: 30_

_Student Name: Sai Tejaswi Koppuravuri_

_Partner Name: Lakshmana Kumar Mettu_

_Class Id: 35_

**Objective:**

The main objective of this tutorial is to create a login and register page using ionic framework. 

**What is Ionic?**

Ionic is open source framework used for developing mobile applications. It provides tools and services for building mobile UI with native look and feel. Ionic framework needs native wrapper to be able to run on mobile devices.Ionic is front end HTML framework built on top of AngularJS and Cordova.

Ionic application can be deployed on web using ionic serve command. On android device using ionic emulate android command.

**Softwares used:**
 Ionic and Brackets IDE

**Steps to create the project:**

* Firstly, we need to install ionic and Cordova using the command _npm install -g ionic cordova_ with the help of Node and npm.

* To check the version of ionic enter the command _ionic -v_

* Then create your application by using _ionic start helloWorld blank_

* Then run the application using _ionic serve_

* Then start the app by either creating the blank app or tabs etc..

* Open Brackets and start modifying the code.

**Code Explanation:**

In order to create the login page.. it is similar to HTML which is as follows..

     `<label for="uname"><b>Username</b></label>`
      `<input type="text" placeholder="Enter Username" name="uname" required>`
      `<label for="psw"><b>Password</b></label>`
      `<input type="password" placeholder="Enter Password" name="psw" required>`
      `<input type="button" onclick="alert('Login successfull')" value="Login">`

Similarly the code snippet of the register page is 


        `Username <input type="text" name="name" placeholder="enter UserName">`
	`First name <input type="text" name="firstName" placeholder="enter FirstName">`
	`Lastname <input type="text" name="lastName" placeholder="enter LasName">`
	`Password <input type="password" name="password" placeholder="Enter Password">`
	`Confirm password <input type="password" name="password" placeholder="Re-enter Password">`
        `<a href="http://localhost:8100/index.html"><input type="button" value="Register"></a>`

Save all the changes made and run the command _ionic serve_ in the command prompt. A browser will be opened with the required application.

**Output Screenshots:**

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab6/Documentation/Cmd.png)

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab6/Documentation/Home.png)

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab6/Documentation/Home1.png)

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab6/Documentation/Success.png)

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab6/Documentation/register.png)

[Video Link](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab6/Documentation/ice_video_20180929-140452.mp4)