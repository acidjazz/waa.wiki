## Medium Feed Update steps

* Open this [link](https://medium.com/we-are-apartments/latest?format=json)
* Click the captcha checkbox
* Copy all of the text you see in your browser
* Open and edit [data.js](https://github.com/acidjazz/waa/blob/staging/data.js) in the staging branch
  * This will require contributor acces
* Delete the contents of the file and paste in the text from the URL 
* Scroll to the begining of the text until you see ```])}while(1);</x>{"succe```...
* Delete everything until the `{` character, keep that and the rest of he file in tact
* These changes will launch a deployment to the `staging` with the updates to medium, or it will fail on CircleCI
* Once you are happy with the changes on staging, make a Pull Request merging [staging into master](https://github.com/acidjazz/waa/compare/master...staging) merging this pull request will launch a deployment to production