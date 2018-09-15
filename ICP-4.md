# ANDROID APP DEVELOPMENT USING ANDROID STUDIO

## TEAM DETAILS:
1. NAME: Nikhil Shravan Krishna Sanka

   CLASS ID: 45

   TEAM NUMBER: 10-1

2. NAME: Sri Venkat Sumanth Sanakkayala

   CLASS ID: 44

   TEAM NUMBER: 10-1

## OBJECTIVE:

* To create an android application which contains a login page with a login button and text translation page using android studio using api. The text translation page contains a logout button.

## APPROACH:

* Create a new project in Android studio.
* Design the login page with username and password textfields along with the authentication.
* Design the text translator page with an input text field to enter the input and a logout button which navigates to the login page upon clicking.
* Use the api's to convert the entered text into desired language.
* We need to create key and value pairs in order to append different languages and the codes.
* We use spinners and configure spinner adapters.
* We create a virtual android device for testing.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4devices.png)

## INPUT:
* Enter the username and password in the login page in their respective input fields.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4loginpage1.png)
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4loginpage2givendetails.png)

* Enter the text in English and choose the language into which you want to convert the text.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4translatepage1.png)

## OUTPUT:
*After entering the text in English and choose the required language into which you want to convert it into. Then press the convert text button to get the output.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4translatepage2.png)

## CODE EXPLANATION:

* To create a login page which takes the username and password as input and validates the given details.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4checkcredentials.png)

* We create a drop down box to select the language into which we want to convert the entered text using a spinner class.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4languagelist.png) 

* To translate the value api converts the text and the translated text stores in the string.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp4translatetext.png) 

* We create a login design page. The login page should launch when we run the application. We do this by drag and drop method.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/loginpagepalette.png)## 

## CONCLUSION:
* In this ICP we have learnt more information about android studio and how to create a virtual android device emulator. We learnt about android directory structures and android programming basics.

## BONUS:
* **Difference between linear,framed,relative and constrained layouts.** 
* Linear Layout means you can align views one by one vertically or horizontally.
* Relative Layout means based on relation of views from its parents and other views.
* Framed Layout means to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame.
* Constrained Layout is similar to a Relative Layout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.

* **Differentiate implicit and explicit intent.**
* **Explicit intents** are used when we know which component we have to call in our own application and do not want to give user free control over which component to use.
* **Implicit intents** are used when we specify general action which can be handled by components of other apps.

* **Do the android apps have main() method.**
* Android apps does not have a main function but we can describe an activity as main activity in the manifest.xml file to have a main activity or else the application wouldn't know which activity it has to launch first.


Video link: https://youtu.be/4Zqj5sTQwwE 


My partners wiki link: https://github.com/sumanthssv1996/cs5551_10-1_ICP/wiki/ICP4
