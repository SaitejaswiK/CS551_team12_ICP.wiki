# Using Weather API

## Name: Sai Tejaswi Koppuravuri
## Class ID: 30

## Partner Name: Lakshmana Kumar Mettu
## Class ID: 35

The task given under ICP_lab2 was 

Create a single page application using the bootstrap framework

1. The page should have two text fields that take state code, for example, MO  and city name: Kansas City.

2. Pass those values and display weather details of the city like temperature and weather condition for next 5 hours.

**Code Explanation:**

`<div ng-app="weather" ng-controller="weatherctrl">`
    `<input type = "text" ng-model = "a.state_c" model = "state">`
    `<input type = "text" ng-model = "a.city_n" model = "city">`
    `<button id="btn" ng-click="getWeather()"> Show Weather </button>`
    `<br/>`
    `<br/>`

The above part of the code is the HTML code where it just displays two text boxes and a "Show weather" button. ng-click is the event handler that describes the action of the button, whereas ng-model is a selector directive which acts like an id.
getWeather() is a function that is to happen when a button is clicked.



 `<div class="weatherModule" >`
        `The weather report at {{a.city_n}}:`
        `<div ng-repeat = "x in items | limitTo:5">`
            `At {{x.FCTTIME.civil}} temperature is {{x.temp.english}} F`
        `</div>`
    `</div>`

The above part of the code is a module which is used to display items that are required. The query which is written in {{}} is an expression. ng-repeat is an iterator function as we need to fetch the data for the contiguous 5 hours. "limitTo"  is a limiter function that is used to limit the number of iterations, whereas FCTTIME.civil and temp.english are the required JSON fields.



` <script>`
    `angular.module('weather', [])`
        `.controller('weatherctrl', function($scope, $http) {`

            `$scope.getWeather = function() {`
            `$http.get('https://api.wunderground.com/api/36b799dc821d5836/hourly/q/'+$scope.a.state_c+'/'+$scope.a.city_n+'.json').success(function(data) {`
                    `console.log(data.hourly_forecast);`
                    `$scope.items = data.hourly_forecast;`

                `})`
            `}`

        `});`
`</script>`

The code which is written in the <script> tag is the javascript code which uses a controller to perform the back-end functionality. $http.get is the HTTP response from the URL i.e., API which run on the web server. $scope is the function that binds to the HTML page. 



**Screenshots**

Step 1: step 1 is the initial page which shows two text boxes and a submit button

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab2/Documentation/First_web.PNG)

Step 2: step 2 is the page where the values of City name and state code are given

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab2/Documentation/step2_web.PNG)

Step 3: The final result display page.

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab2/Documentation/step3_web.PNG)

**Video Link:**
[Video URL](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab2/Documentation/Demo_lab2.mp4)
