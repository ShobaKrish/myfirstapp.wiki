Windows Automation 
Winapp driver (Appium) tool
Winapp is a Product of Microsoft, using this driver we can automate Windows applications, 
classic Windows applications, universal Windows applications, and mobile applications.
We can use this driver on the top of a Selenium library. 
This is a Selenium-like UI Automation tool. It is an Appium — compatible WebDriver server for Windows applications. It supports testing Universal Windows Platform (UWP) and Classic Windows (Win 32) applications. 
 
 
Prerequisites:
1.	Windows 10 OS 
2.	Visual Studio 2013+
3.	Winapp driver.exe
4.	Inspect.exe for identifying your element value 
5.	Window app for automate
6.	Your PC should be on Developer mode (ON) 

Steps to follow for setup process:
1.Download and Install the WindowsApplicationDriver.msi
2.Turn on Developer mode ( Settings- USe Development Features - choose developer mode)
3.After installation is completed go to C>>Program Files (x86) >>Windows Application Driver
4.Double click on WinAppDriver.exe for run the Windows application Driver 
Windows Application Driver listening for requests at: http://127.0.0.1:4723/
5.Install windows Inspect.exe.
6.Open Visual Studio 
Click on File>>New>>Project
7.Click on Test for creating a unit test project
8.Open NuGet Package Manager t2o install Appium Driver
Click on Tools >>NuGetPackageManager>>Manage NuGet PackageFor Solution.

Automated Test script
Sample code to create test session for Windows Notepad
1.Create New Unit Test Project
 

2.Create Unit Test class and write the Test script.
 

3. Provide the Windows app Drive URL and the executable path of Notepad.
Windowsappdrive URL: http://127.0.0.1:4723
Windows Application Driver listening for requests at: http://127.0.0.1:4723/
Executable path :    C:\Windows\System32\notepad.exe

4. Add required reference files 
1.Webdriver
2.Webdriver.support
3.Castle.core
4.Appium.Net
5.Microsoft.VisualStudio.QualityTools.UnitTestFramework
 


5. Introduction to Appium 
Appium is an open source cross platform test automation framework for use with native, hybrid and mobile web apps. It drives iOS, Android, and Windows apps using the WebDriver protocol. Appium has the ability to automate Windows PC Desktop apps. This driver relies on a project from Microsoft called WinAppDriver, which is an Appium-compatible WebDriver server for Windows Desktop apps (and more in the future). WinAppDriver is often abbreviated "WAD". WAD is bundled with Appium and does not need to be installed separately.
Platforms supported are:
•	iOS
•	Android
•	Windows
•	FirefoxOS

 Installing Appium in Windows machine using node js 
Step 1 : Check if node.js is installed on your system node --version npm --version 
Step 2 : Download node.js installer https://nodejs.org/en/download/ 
Step 3 : Run the installer & install node.js & npm
Step 4 : Open command prompt and issue following commands
Check if node.js & npm are installed node --version npm --version where node where npm 
Step 5 : Install appium with node.js  
npm install -g appium  // get appium
npm install wd   // get appium client
appium &         //Start appium

Step 6 : Check if appium is installed appium -v where appium 
Step 7 : Start appium 
Note: Appium will install WindowsAppDriver automatically.
You can explicitly install WindowsAppDriver.exe from 
https://github.com/Microsoft/WinAppDriver/releases

Installing Appium in Windows machine using Appium Desktop client 
Step 1 : Download appium desktop client http://appium.io/ https://github.com/appium/appium-desk... 
Step 2 : Install appium desktop client 
Step 3 : Start appium through appium desktop client To check appium installation & dependencies Install appium-doctor https://github.com/appium/appium-doctor 

Using Appium Desktop To Locate Elements

Appium provides you with a neat tool that allows you to find the the elements you're looking for. With Appium Desktop you can find any element and its locators by either clicking the element on the screenshot image, or locating it in the source tree.
 Appium Desktop has a simple layout, complete with a source tree, a screenshot, and record and refresh buttons, and interaction tools.

 
 
 
For one macco, similar process is followed. After creating a session appium takes the screen shot of Launch one maaco page.  Locate the element for the button click.
 
