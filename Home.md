Welcome to the cameraStorageApp01 wiki!


Goal : create a CameraStorageApp01.

	1 -> create  CameraStorageApp01 with only camera features first.

	2 -> add to CameraStorageApp01 the storage features.



 	1 -> Tutorial 1:  Use The Android And iOS Camera With Ionic Framework
	Tutorial Video : https://www.youtube.com/watch?v=lxrsT4n86YI
	Tutorial Article : https://blog.nraboy.com/2014/09/use-android-ios-camera-ionic-framework/


 	2 -> Tutorial 2 :  Use SQLite Instead of Local Storage In Ionic Framework
	Tutorial Video : https://www.youtube.com/watch?v=hDWxfpLIIvo
	Tutorial Article : https://blog.nraboy.com/2014/11/use-sqlite-instead-local-storage-ionic-framework/


1 -> create  CameraStorageApp01 with camera features

	Name of the Directory project : ionicProjects
		
	Name of the IONIC App project : cameraStorageApp01

		1- open a terminal in windows : cmd
		2- in the terminal create a new Ionic Project directory :
		  	-  mkdir ionicProjects
		3- after tape  
			-  cd ionicProjects
		 	-  npm install -g cordova ionic
			-  ionic start cameraStorageApp01 blank
			-  cd cameraStorageApp01 
			-  ionic platform add android        
			-  ionic platform add ios	# this is work only if you are in MAC
			-  cordova plugin add org.apache.cordova.camera

		4 - download the latest release of ngCordova and placing the ng-cordova.min.js file in your project’s www/js directory.
		 
		5 - Edit www/index.html and www/js/app/js file
		     
		     - > See tutrorial : https://blog.nraboy.com/2014/09/use-android-ios-camera-ionic-framework/

		6a - ionic serve     # to view in the browser
		6b - ionic run android # to view it in the emulator
		6c - ionic upload # to view it in ionic view app in android or IOS



2 -> add to CameraStorageApp01 the storage features

	Name of the Directory project : ionicProjects
		
	Name of the IONIC App project : cameraStorageApp01

		7 - in the terminal tape : codrova plugin add https://github.com/brodysoft/Cordova-SQLitePlugin.git

		8 - Edit www/js/app.js : 

		  a - add at the begin of the file :     var db = null;

		  b - add $cordovaSQLite in this line :  .run(function($ionicPlatform) {
			- >  .run(function($ionicPlatform, $cordovaSQLite ) {

		  c- add in    $ionicPlatform.ready(function() { ............... } ); 
		       - > if(window.cordova){
           		    db=$cordovaSQLite.openDB({ name: "my.db" }); //device
   			   }else{  db=window.openDatabase("my.db",'1','my',1024 *1024 *100); //window
    			  } $cordovaSQLite.execute(db, "CREATE TABLE IF NOT EXISTS people (id integer primary key, firstname text, lastname text)");

		  d- add in  $cordovaSQLite in this line : exampleApp.controller("ExampleController", function($scope, $cordovaCamera) { ....}
			-> exampleApp.controller("ExampleController", function($scope, $cordovaCamera, $cordovaSQLite ) { ....}

		  e- add  $scope.insert = function(firstname, lastname) {.... }
 			in	example.controller("ExampleController", function($scope, $cordovaSQLite) { ... }
		 
	          f- add  $scope.select = function(firstname, lastname) {.... }
 			in	example.controller("ExampleController", function($scope, $cordovaSQLite) { ... }
		9- Edit www/index.html
		
		  a- add in :  <ion-content ng-controller="ExampleController"> ... </ion-content>
			<button class="button" ng-click="insert('bilel','ng')"> INSERT</button>
    			<button class="button" ng-click="select('ng')"> SELECT</button>
			 
		  