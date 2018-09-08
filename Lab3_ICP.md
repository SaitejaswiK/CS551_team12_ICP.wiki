# MashUp Application

Class Id : 30

Name : Sai Tejaswi Koppuravuri

Partner Name: Lakshmana Kumar Mettu

Class Id : 35

**Objective:**

The main objective of this application is to create a mashup application using two API's. In this lab, we have used two API's called Nutritionix and Watson API.

**Task:**

The task under ICP_3 is:

Make a Mashup application using nutritionix api to display following info :Calories and serving weight in grams, also use Watson Text to speech api to speak out the searched keyword
Your search term = Whole chicken

**Languages/Softwares used:**
* Webstrom
* HTML5
* Angular js
* CSS
* Javascript

**Application Screens:**

Screen 1:
The initial screen when the program is executed which shows a text box and get info button 
![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab3/Documentation/Screen1.PNG)

Screen 2:
Searching for the recipe:
![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab3/Documentation/Screen2.PNG)

Screen 3:
Obtaining results and a play button:
![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab3/Documentation/Screen3.PNG)

Screen 4:
Playing the audio:
![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab3/Documentation/Screen4.PNG)

**Code Explanation**

HTML Code:

`<div ng-app="food" ng-controller="calories" class = "food_class" align = "center">`

        `<input type="text" placeholder = "Enter the recipie" ng_model="food_item" model="food_item" >`
        `<button type = "btn" id="btn" class = "btn btn-primary" ng-click="getCalories()"> Get Info  </button>`
        `<br/>`

        `<br/>`
        `<div class="caloriesModule">`
            `<p class="weightcalories" ng-bind-html-unsafe="Caloriesout.html"></p>`
            `<div class="data" ng-bind-html-unsafe="data.html"></div>`
        `</div>`
`</div>`

The above part of the code is the HTML code where it just displays a text box and a "Get Info" button. ng-click is the event handler that describes the action of the button, whereas ng-model is a selector directive which acts like an id. getCalories() is a function that is to happen when a button is clicked. ng-bind-html is a function that binds two HTML pages.

``<script>``
    ``angular.module('food', [])``
        ``.controller('calories', function($scope, $http) {``
            ``$scope.getCalories = function() {``
                ``$http.get('https://api.nutritionix.com/v1_1/search/'+$scope.food_item+'?results=0:1&fields=*&appId=5bb808e9&appKey=d655fc088a2411ff7c354d965cdb388f').success(function(data) {``
                    ``//console.log(data.hits);``
                    ``calories =data.hits[0].fields.nf_calories;``
                    ``weight = data.hits[0].fields.nf_serving_weight_grams;``
                    ``console.log(calories);``
                    ``$scope.Caloriesout = {``
                        ``html: "Total Calories ="+ calories + " </br>Total Weight =" + weight``
                    ``}``
                    ``$scope.data = {``
                        ``html: "<a class=\"btn btn-primary\" href=\"https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=b44f949c-5402-4f16-8730-133ca332d157&password=cZYhb5c3Wiuj&text="+ " total calories is "+ calories +"and total weight is " + weight+"\" >click here </a>"``
                    ``}``
                ``})``
            ``}``
        ``});``
``</script>``

The code which is written in the <script> tag is the javascript code which uses a controller to perform the back-end functionality. $http.get is the HTTP response from the URL i.e., API which run on the web server. $scope is the function that binds to the HTML page.

[ICP_3 Video Output](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab3/Documentation/20180907_214129.mp4)





