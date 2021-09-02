
* Edit [medium.yml](https://github.com/acidjazz/waa/blob/staging/data/medium.yml) in the `staging` branch and go ahead and commit
  * If you are updating the medium articles, change the file to your liking
  * If you want to just update the google spreadsheets and other data, add or remove a new line at the bottom
* These changes will launch a deployment to the `staging` with the updates to the home page and articles page
* Once you are happy with the changes on staging, make a Pull Request merging [staging into production](https://github.com/acidjazz/waa/compare/production...staging) merging this pull request will launch a deployment to production