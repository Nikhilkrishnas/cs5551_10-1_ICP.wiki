# CREATING A MASHUP APPLICATION TO DISPLAY CALORIES AND SERVING WEIGHT IN GRAMS, ALSO USE WATSON TEXT TO SPEECH API TO SPEAK OUT THE SEARCHED KEYWORD.

## TEAM DETAILS:
1. NAME: Nikhil Shravan Krishna Sanka

   CLASS ID: 45

   TEAM NUMBER: 10-1

2. NAME: Sri Venkat Sumanth Sanakkayala

   CLASS ID: 44

   TEAM NUMBER: 10-1

## OBJECTIVE:
 * To create a web page that displays the calories and total weight of a food item in grams using the nutritionix api and 
   Watson api(text to speech api) that gives out audio of the searched term.

## APPROACH:
* Create a new project in webstorm.
* Create a new html file to write the code.
* Include the api's that are required to retrieve the data in the script tag.
* Create a nutritionix unique app id and app key.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3nutritionapi.png)
* Create the watson text to speech api username and password.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3txttospeech.png)
* Replace the nutritionix app id and app key in the api.
* Replace the watson text to speech api username and password.
* Make use of bootstrap forms to provide styling to the page.
* The output consists of a text input field to enter the food item name.
* After clicking the button calorie and total weight of the food item will be displayed along with the audio of the 
  searched item.

## INPUT:
* The input consists of one text field that takes the food item name.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3pgdesign.png)
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3output0.png)

## OUTPUT:
* To get the output we type the desired search term(i.e name of the food item).
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3output1.png)

* After typing the name of the food item the calorie and total weight will be displayed including the audio file being 
  played on the background.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3output2.png)

## CODE EXPLANATION:
* We used the cdn in the source code.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3src.png)
* Design the page using bootstrap forms to bring a better design to the page.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3pgdesign.png)
* Make use of the nutritionix api by using your app key and app id to retrieve the data.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3nutritionixapicode.png) 
* Make use of the watson text to speech api by using your username and password.
![](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/blob/master/destination/icp3txttospeechapicode.png)

## CONCLUSION:
* This ICP helps us to learn more about usage of the api's and bootstrap. Angular js is used to retrieve the desired data from the api. This helps us to create a mashup application using two different apis.

My partners api: https://github.com/sumanthssv1996/cs5551_10-1_ICP/wiki/ICP3