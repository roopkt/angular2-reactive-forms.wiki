Welcome to the angular2-reactive-forms wiki!
I am using Visual Studio Code for this project
## push to git

In order to push to git I run  below command in Visual studio code.
```cli
 git push --set-upstream https://github.com/roopkt/angular2-reactive-forms.git master
```

## push to github pages
```
angular-cli-ghpages
```
## Add bootstrap
 * run below npm script 
```
npm install --save bootstrap
```
 * Then add below things in angular-cli.json file
```javascript
 "styles": [
            "../node_modules/bootstrap/dist/css/bootstrap.css",
            "styles.css"
        ],
        "scripts": [
            "../node_modules/jquery/dist/jquery.min.js",
            "../node_modules/bootstrap/dist/js/bootstrap.min.js"
        ],
```
 * add below in style.css
```javascript
@import "../node_modules/bootstrap/dist/css/bootstrap.min.css";
```