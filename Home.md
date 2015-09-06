### Running and building
To run the app in the browser
```
cd ~/Downloads/workspace/CarboNation
ionic serve
```
To build the app and run it on your phone
```
# make sure it's connected and Linux can see it
adb devices
# run it
adb run android
```

### Git help
```
# see files that changed
git status
# see changes to files
git diff
# see changes to a specific file
git diff <filename>

# commit changes
git commit -m '<message>' <filename(s)>
# push changes to github
git push

# pull changes from github
git pull origin master
```

### Useful resources
* [Ionic HTML elements](http://ionicframework.com/docs/components)
* [Form inputs](http://ionicframework.com/html5-input-types/)
* [Ionic demos on Codepen](codepen.io/ionic/public-list/)
* [Ionic blogpost about GPS tracking](http://forum.ionicframework.com/t/can-i-build-gps-logging-on-map-in-ionic/9296/9)
* [General HTML tutorials](http://www.codecademy.com/en/tracks/web)
* [Angular (js) documentation](https://docs.angularjs.org/guide/controller)
* [Get distance from lat/lng](http://andrew.hedges.name/experiments/haversine/)