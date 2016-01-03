# **angular-captcha **
### Bower install:
 bower install angular-captcha --save

![](https://11b0bd741a3791a2561f4be57b1c145a06d48228-www.googledrive.com/host/0B2LaahIQL54hYjE4WGo4ci1QOVU)
###properties: 
**1.captchamatcher :** 
                   you can get current captcha text form this object

**2.expected :**
               It is have following values. based on the param you will get captcha default values are Numbers and Alphabet in lowercase and uppercase 
* N: Numbers only
* A: Alphabets only
* NAU : Numbers and Alphabet in uppercase
* NAL : Numbers and Alphabet in lowercase

**Example :**

`<captcha expected="NAU", captchamatcher="myMatcherProp"></captcha>`
form you controller you can get captcha value form $scope.myMatcherProp

`<!DOCTYPE html>`
`<html>`
  `<head>`
    `<link rel="stylesheet" href="style.css">`
    `<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.5/angular.min.js" ></script>`
    `<script src="angular-captcha.js"></script>`
        `<script >`
`angular.module('samplecaptcha',['captcha']).controller('sampleCtl',function($scope) { `
  `$scope.validate = function() {`
    `if( $scope.captchaText===$scope.matchText) {`
      `alert("Valid");`
    `}else {`
      `alert("not valid");`
    `}`
  `};`
`})`
`</script>`
`</head>`
  `<body ng-app="samplecaptcha" ng-controller="sampleCtl">`
    `<div>Sample Captcha :</div>`
  `<captcha expected="NAU", captchamatcher="captchaText"></captcha>`
  `<br><br><br>  `
  `<p>`
    `<span>Captcha Text From Controller : </span>    `
   `<b> {{captchaText}}</b>`
  `</p>`
  `<p>`
    `Enter Text: `
    `<input ng-model="matchText" />`
    `<button ng-click="validate()">Clicke for validation</button>`
  `</p>`
  `</body>`
`</html>``
  
**DEMO:**
http://plnkr.co/edit/rCqvXwTOYxWmlJ8S9S9w?p=preview
