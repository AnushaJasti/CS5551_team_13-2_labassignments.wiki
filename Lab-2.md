Lab Assignment Submitted by Team : 13-2

Member 1 : Anusha Jasti

Class ID : 18

Member 2 : Joshmitha Tammareddy

Class ID : 49

***
**Objective :**

Task 1: To create an android application using any Machine Learning API and any of the smart phone hardware features like Sensors/Camera/Media/Connectivity/Maps etc.


Task 2: To create an ionic application which is a mashup of two web services out of which one should be a machine learning and the other should be a cordova plugin.

***
**Approach :**

Task 1: For the Android application IBM Watson Speech recognition is used as the Machine Learning API, Camera as smartphone hardware and Firebase is used for Login and Registration Page.

Task 2: For the Ionic application we have used as Machine Learning API and Google Video Search API. Camera and QR Code as the Cordova plugins used.

***
# Part I : 
## Android Application
The android application has three parts in it:


**1.The Login and Registration pages :**

* In this page the user can register to the application. Once they are registered they can log in to the application whenever they want using their credentials.
* To deploy Firebase into Android we use the following code which we get when we create our firebase account in chrome.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/FirebaseAndroid.PNG?raw=true)


* The login details entered are verified from the firebase.

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output1.jpeg?raw=true"  height="500" width="300">

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output3.jpeg?raw=true"  height="500" width="300">


* Upon clicking the register button the page redirects to the RegisterActivity.class page from the Main page.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/intentandroid.PNG?raw=true)


* The formats for the registration fields are also verified and if the details do not match then registration will be unsuccessful and also if the password entered is incorrect while logging in it shows a password mismatch.

* If all the details for the registration page are not entered it prompts an error saying "Please fill in all the details" at the end of the page as a message.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/PasswordAuth.PNG?raw=true)

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output2.jpeg?raw=true"  height="500" width="300">


**2.Home Activity :**

* In the home activity we used the Machine Learning Watson's Visual Recognition API.

* "IamOptions.Builder()" function should be called along with the API key inorder to retrieve results .

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/VisualAPIInput.PNG?raw=true)



**3.Features :**

* We use camera as the input for the Visual Recognition API.This API helps in recognizing the image taken and displays the name of the item in the image.

* This is the code required to open camera in our application.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/CameraOpen.PNG?raw=true)

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/VisualAPICode.PNG?raw=true)

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output4.jpeg?raw=true"  height="500" width="300">

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output5.jpeg?raw=true"  height="500" width="300">


***

# Part II : 
## Ionic Framework
The ionic application also has three parts
1. It has a login and register page. The user has to register to the ionic application so that they can login.
We use Firebase to store the user credentials and the images taken by the user.

The following snippet is the script code for firebase authentication.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/FirebaseIonic.PNG?raw=true)


* The login page has the login content that is the email and password.It also has two buttons, login- to login directly if you have already registered and register- to register if you are not registered.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Login.PNG?raw=true)


<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%201.jpeg?raw=true" height="500" width="300">


* The login function verifies the details entered from the firebase.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/LoginFunction.PNG?raw=true)

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%202.jpeg?raw=true" height="500" width="300">


* The logout page redirects to the login page when you click on the logout button.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/LogoutRedirect.PNG?raw=true)


2. It has a home page which consists of the Take Photo and Logout buttons.The camera used here is imported from the Cordova plugin.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Camera.PNG?raw=true)

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%203.jpeg?raw=true" height="500" width="300">

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%204.jpeg?raw=true" height="500" width="300">

* These are the pages we created which a user can access after logging in.

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%205.jpeg?raw=true" height="500" width="300">


3. We use QR code and Video Search to create a mashup application.

* For QR code we can enter any input in the text box and we get the input in the form of QR code.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Barcode.PNG?raw=true)

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%206.jpeg?raw=true" height="500" width="300">

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%207.jpeg?raw=true" height="500" width="300">


* In Video search you can give the name of the video you want to search and you get the videos related to the search and also the channel in which they are present.

* This is Google Video Search API which is used to search videos.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/VideoAPI.PNG?raw=true)


* We will have a text box to enter the input that is the name of the video you want to search and you get all the results related to the channel and also in which channel they are available.

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/VideoSearch.PNG?raw=true)

<img src="https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Output%208.jpeg?raw=true" height="500" width="300">

***

### Video Link :  
https://drive.google.com/open?id=1wYbn_yYioljrbWOmcN-kjg07TEoD44Ng

***

### Contribution:


Android Application : Joshmitha

Ionic Application : Anusha

![](https://github.com/AnushaJasti/CS5551_team_13-2_labassignments/blob/master/Lab%202/Documentation/Screen%20Shot%202018-10-13%20at%202.01.56%20AM.png?raw=true)

***

### References:

https://youtu.be/QETnC6SEwa0

https://www.kdnuggets.com/2017/02/machine-learning-data-science-apis-updated.html

***

### Conclusion:

We have learned how Machine Learning can be used with Android and Ionic.