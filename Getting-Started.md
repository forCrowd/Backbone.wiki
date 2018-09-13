In order to run this project on a **Windows** operating system, follow these steps:

* 1/8) Install [Visual Studio 2017 Community Edition](https://www.visualstudio.com/downloads/)  
Latest tested version: 15.8.x

* 2/8) Install [node.js & npm (Windows Installer)](https://nodejs.org/en/download/)  
Latest tested version: 10.5.x & 6.4.x

* 3/8) Install [Github Desktop](https://desktop.github.com/)

* 4/8) Fork our project on [Github](https://github.com/forCrowd/Backbone)

* 5/8) Clone the project to your computer.
  * Open **Github Desktop**.
  * Select **Clone a Repository** option.
  * Type **[your-github-username]/Backbone** in the "URL or username/repository" field.
  * Click **Clone**.

* 6/8) Open the solution by using **Visual Studio**.
  * In **Github Desktop**, click **Repository - Show in Explorer** menu item.
  * Open the solution in Visual Studio by double clicking on **Backbone.sln** file.

* 7/8) Start **WebApi** application in Visual Studio.
  * Click to green **Play** button in the menu bar.
  * During **build** operation, Visual Studio will start downloading **Nuget** packages. This part may take up to couple of minutes.
  * After the packages will be restored, the server will start running and it will open the default page in your browser in the following url:  
[http://localhost:15001/](http://localhost:15001/)
 
* 8/8) Prepare and start **AngularClient** application by using "npm".
  * Open **AngularClient** folder in your command console.
  * Execute **npm install** command, which will start downloading **node** packages. This part may take up to couple of minutes.
  * Execute **npm start** command, which will start running the client application.
  * Open the client application in your browser by navigating to the following url:  
[http://localhost:4200/](http://localhost:4200/)

Voila! Now our application is ready on your computer and you can start playing with it.

## Admin & Sample users

The application comes with two default users that you can use: admin & sample. Their passwords are set to the installation date.

Username: admin | sample  
Password: [yyyymmdd] (e.g. 20180101)

## Having trouble?

In case if you encounter any issues, please feel free to contact us, as we are keen on making our setup hasslefree.
