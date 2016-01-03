# **angular-captcha **
### Bower install:
 bower install angular-captcha --save
###properties: 
**1.captchamatcher :** 
                   you can get current captcha text form this object

** 2.expected :**
               It is have following values. based on the param you will get captcha default values are Numbers and Alphabet in lowercase and uppercase 
* N: Numbers only
* A: Alphabets only
* NAU : Numbers and Alphabet in uppercase
* NAL : Numbers and Alphabet in lowercase

**Example :**

`<captcha expected="NAU", captchamatcher="myMatcherProp"></captcha>`
form you controller you can get captcha value form $scope.myMatcherProp

**DEMO:**
http://plnkr.co/edit/rCqvXwTOYxWmlJ8S9S9w?p=preview

