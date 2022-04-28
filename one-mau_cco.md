One Maaco is a customized version of AutoFocus built specifically to specifications for Maaco, the American franchisor of auto painting and collision repair shops. It is used by Body shops in US and Canada (Body Shop – Car service centers). When user enters in the registration info for Maaco, it will invoke the installation for the One Maaco version of the product. There are over 500 Maac


The various roles of the users of the Application are listed below:

S.No.	Role 	Description
1	Shop Employee	They are the employees of the body shops who access auto focus application and send business alerts, audits, events to customers.
2.	Vehicle Owner/Customer 	They are the customers who bring in their vehicles to the body shops
3.	Multi shop owner	Owner of the body shops, regional managers. 
4.	Vendors 	Those who supply parts for vehicles. 
5.	Solera/Audatex employee provisioning team.	They are customer service team that maintains shops and users.



2.	Design and Architectural Overview

2.1 Application Architecture and Design

  AutoWatch contains several components that are mainly developed using
•	C#, .NET Framework 4.5, ASP.NET
•	Windows Service, WCF
•	MSSQL, MSSQL Express edition. Version – 2012 or 2014
•	Visual Basics, Version 6. 
•	TABLEAU, version 9.3.0
•	Web API and Angular 2.0 


2.3 Components of One Maaco
         One Maaco comprises of several applications and services that work together. They are                   
         listed below:

S. No	Components
	Summary
1	Auto Focus OM EXE	OneMaaco or AutoFocus Application is the main solution, and most of the other components are linked to this. Windows based application. Every machine in shops install the OneMaaco application.
2		AF Sync Windows Service	AF Sync is a windows service which is responsible for the data collection. It is not installed in all the client machines. It is installed only in server machine in shops. There are around 120 tables which will sync from shop database to Afsync database. In specified intervals the windows service will pull the data from local host and push the data to Afsync database through the web service. Windows service queries the shop database every 2 minutes. Whatever modifications like insertion, deletion, update that happens to the tables will be pulled from local host databases and pushed to AFSYNC. For some specific cases, data from Afsync database is also sent to each shop database.
3	Autofocus Register	AutoFocus register is used to maintain versioning of the application Every time the login happens the AF.exe checks the version using the AF registration server and the latest version is updated.
4	AF Sync Database	All shops maintain a separate database but all the data from these are stored in the central database called AF database of One Macco.
	
5	Consolidated Services	The consolidation service brings together all the services available in One Maaco so that it can be accessed through the task bar from the One Maaco Icon. Manage Nightly Backup is a window service which is installed in client machine. It will take the backup of local database. Time and backup path location should be mentioned. Based on the time, backup will start automatically. The database backup's will be stored in the folder - C Drive - Audatex iAutoFocus - Backup's
6	Admin.Audatex.crs.com




	This is a web application. This website is mainly used by Support team. Sync shops will show the number of shops connected to the AF sync Database. It contains ShopUId, ShopName,City,DatabaseUID, Active etc. Support team can activate/deactivate the shops. If we want to activate or deactivate 

the client, if we want to stop a service support team can do this in admin.audatex.crs.com.
7	Corporate.Onemacco.com	This site also is used by Noel or support team. We can modify the fleet discount value for shops in this site. When we modify the discount, records are updated in the Afsync table. As the corporate site is connected to Afsync database. Automatically window service recognizes the updated record and pulls the data from AFSync and update the shop database.
8	AudaExploreSettings	This is a part of - AutoFocus Synchronization Windows service). This is basically an exe. Using this exe only client can set to which database they need to connect. We provide the SQL username and password in this setting and we can verify the connection. Whenever we point to this application this windows service pulls the data from shop database and it will send to Afsync through web service. Sync Interval can be marked here. We can keep a minimum of 60 seconds. It is installed in the client machine in the following path. C://Programfiles/AudaExplore/AudaExploreSync/AudaExploreSettings.exe.
9	AudaExplore AutoFocus Synchronization Webservice	AF Sync web service is only hosted in our server, the windows service is present in shop’s client machine. In specified intervals, the windows service will take data from the shop databases and connect with the web service. The web service will push the data into the Afsync database.  For some specific cases, data from AFSync database is also sent to each client database.
10	Afsync maintenance	It is an application exe. This will get installed in our solera server. We can open windows task scheduler and configure this exe. So that it runs according to the scheduled task. Developers, product owners use this. It will generate a report to a common mail group on details of what all data is syncing. It will connect to AFSYNC server get the records that needs to be displayed. This application runs daily and sends the report. The report also contains list of sync issues and other details.
11	Tableau	This is a reporting tool. Used for data visualization and for comparing data. Have many reports which are used by clients for analyzing the data. The tableau reports are created by connecting to the Afsync database.
12	Auto Import Service	Built in C#, .net framework. It is a windows service. It extracts the CIECA files and writes it to database through ADO.NET.
13	Polaris WSBR Task	Latest WSBR data is sent to a third party called Polaris via Email. This generates a report that is sent to all the customers on every Friday Evening that includes - Invoice, Payment, Sales amount etc.
14	Job Track EXE	By using job track we can allocate workorder to employees. This component alone is done in VB6. 
15	Enterprise Service.	This is built in, net framework, web API. This makes web API calls to Enterprise system. 

3.	Database

•	Microsoft SQL Server is used to create and develop databases in One Maaco. 
•	The application database is maintained at each Maaco or Autofocus shops
•	AFSync is the main database used in this application.
•	CRS is another database which is used for authentication purposes during Afsync 
•	If there are any issues in a shop, database backup of that shop is obtained for analysis.
•	The One Maaco shops database name starts with letter M0, M1 or M2.
•	Few of the Auto Focus shops database examples are CountryLineDB, Auto crafters, RoysWestSide, RobertsCollision, PrecisionBodyFrame. 
•	The One Maaco shop data entered by the shop employees will be stored in their local database. 
•	The shop data's will be passed to AFSYNC database through windows and web service. 
•	All the shops data will sync to AFSYNC database every 2 minutes.
•	The center number will be given as the local shops database name.

Entry number and Work Order Number
•	Estimate is when the customer comes and the corresponding estimator provides the estimate, like how much is the body labour, about repairs etc.
•	When an estimate is created, entry number will be generated.
•	Created estimate is moved to work in progress when the customer accepts the cost and estimate provided.  And after which the Date In is provided which creates the Repair Order number.
•	All Work in Progress, every estimate, every completed work, all their records will be there in Work Order Table. 
•	Repair Order number in front end -> Work Order Number in backend.

Important tables are mentioned below. In every table the Entry number is the key to search.
SELECT * FROM WorkOrder WHERE EntryNumber = 38921
SELECT * FROM LineItem WHERE WOEntryNumber = 38921
SELECT * FROM Totals WHERE WONumber = 38921
SELECT * FROM Sale WHERE WorkOrderId = 38921
SELECT * FROM Payments WHERE WONumber = 38921    

4 Business logic inside DB
•	Database name that starts with M1, M0, M2 these are One Maaco database.
•	Other database like Precision, Country line etc. are Auto Focus database. 
•	IsMaacoShop is a column used in the tables to identity if the shop is OneMaaco or not. If the value is 1 then it is OneMaaco or it is Autofocus.
•	After restoring One Maaco and Auto Focus database we need to run scripts. Because few reply email address, working folders column values which are used in prod should not be used in development for testing. We need to update these to our email address or make them null.


 
4.13 Closing tab in Repair order	
•	Create New Estimate -> fill in the mandatory details [First and Last name, Rate Type, email etc.] -> change the estimate date according to the constraints -> save.
•	After saving it asks for Add New Line in the Repair Line screen
•	Navigate to Closing Screen it shows GLClosing amount, GLActualamount, TaxRate is loaded based on selecting RateType on the Estimate screen.
•	Closing tab has all the values in it that is emitted from Total Table. 
•	Tax rate is displayed in accordance with the tax type selected.

 

4.14 Tax rate and tax type
•	Navigate to the page Accounts
•	FileSettingsRates&TaxesAccounts which opens the General Ledger page which has the Tax settings in it from which the tax rates are predefined accordingly.
•	New RateType can be added here you can change the RateType to the existing Estimation
•	The rate of the tax changes with the GL code found in General ledger.
•	Grand Total screen is the one which is showing Grand Total value,
•	Based on GL Code tax Rates will be update on Closing Screen.
•	Grand Total screen is the one which is showing Grand Total value.
4.15 Adding new Tax Rate
•	Table: GenLedgerCustomRates
•	If needed, we can add a new tax type with customized Tax rate according to our need. For that click on button Add New at right top corner and we can edit the values in it accordingly.
•	Example query: Select * from GenLedgerCustomRates where Ratename = ‘sampleRate’.

 
‘
4.16 Tax Settings
•	Tax name in the Estimate page can be changes with the help of this tax Settings.
•	File -> Settings -> Rate & tax -> Tax Settings.
•	One can specify the name for Tax 1 and 2 in this tab and that is reflected in Estimate and Closing Tab of Repair order.

 

•	The tax rate shown in closing tab is combination is Tax 1 and 2 summed up.
•	The total amount to be paid is shown in Closing tab along with the Admin, Payment tabs.
•	The need of Tax 1 and 2 is to estimate the tax to be paid which can be excluded in the calculation which is done by checking the check box of Tax 1 Exempt and tax 2 Exempt in admin tab.

4.17 Material calculation
•	Path in One Maaco application - File -> Settings -> Rate &Tax  -> Material Calculation. Table: GenLedger
•	The button WSBR Group Order in General Ledger form helps us to change the order of the GL code as per our requirement which is eventually changed in Repair line form as well.

 

•	On opening Material Calculation, we can edit the rows in it by directly clicking on the name to be edited. 
•	To add a new line, click on New calculation at the bottom. The below screen will be displayed. 

 

•	In Calculate on tab as shown in the screenshot above - you need to add all the services needed to be done for that request. If you give the GL code and Calculate On as same Value, it throws an error.

4.18 Labour Allocation
•	Activities-->Payroll-->Time clock Tracking per repair order this is separate VB-6.0 exe file
 


•	The Exe will be available in iAutoFocus JobTrack by using this we can allocate workorder to employees
•	Navigate to PayRollTimeClock Admin where Admin have access to change employee working date and start time End time for particular workorder and we can do it for WSBR week.
 


•	Navigate to RepairLinesLabor  it will show Labour Allocation & Flagging.  So based on Start Time and End Time of Employee Labour charges will be calculated on this screen

 


•	In the Labour Allocation & Flagging screen we have access to change the labour even after      assigned
•	White button is used to create new allocation for another employee
•	In the Back-End DB there is table called Labour which contains Work order details and Employee ID  
•	Profile table contains the details for Employees
•	Time Clock Department Mapping window describes about GL Type Description and which department the Labour belongs to.
4.19 Tech Interface
•	Tech Interface allows employees to log in and log their hours.
•	It can be accessed from Activities -> Payroll -> tech interface. Here it asks for password.
•	This password we can get from the Activities -> Contacts -> Employees -> Account Tab and note the pin from Employee PIN.
•	Enter that PIN in Tech interface and log in. Below page will be displayed. 
 



•	Hence from the activities -> work in progress find a BL technician which has no employee assigned.
•	Take that work order ID and give it here and the next page shows you the time assigned for that Work Order and you can flag your time there.
•	The project location for tech interface is found in iAutofocus.timeclock project.

 

•	Once you flag your working hours there, you can check the time flagged in - Repair Order -> Repair Line -> Labour. As displayed in the below screenshot:
 

4.20 Data Integrity
•	If there occurs any data Mismatch, before submitting few scripts are run, that check for few rules if matched and shows the integrity of the data. Code: PayrollReviewForm
•	Navigation through portal: Go to Activities -> Payroll -> Pay Employees tab.
•	In this case if there is any issue with the integrity, only then a button Integrity Check would appear. It appears with some Validation rules that runs in the backend.
 

•	On clicking the Integrity check button, it lists all the integrity issues associated with that. As shown below: 
 


Checking Integrity with WSBR screen:
•	It is the same integrity check button that appears in the WSBR screen if any issue in that data. Code: WSBRFixedForm
•	Navigation through portal:  Go to Activities -> view/Transmit/ Finalize WSBR
•	On clicking that integrity Check button, the issues are listed which must be resolved and then Finalized.
4.21 Email Changes
•	This is on how to manage the Email and its details that are send to the customers and the various settings on that part.
•	Go to File -> Settings -> Application -> Company Info Settings- > Email Configuration tab
•	It shows the details like:
o	SMTP server 
o	Email address and password
o	Port Details etc.

 

•	Use Default Email client must be checked if you want the Machine setting’s default Application that you use for Email is to be used.
•	While the from and to address are all hardcoded in the database. Table: NotificationEmailSettings
Various reports can be sent to the customer or the developer depending upon the type of files sent. So, emails are sent from various places like:

4.21.1 Method 1: System Reports
•	Open any report for example - System Reports 
•	Click on Preview for any Data and click on Reports which shows the report of that Data with a Button Email Export.
 


•	It shows the Default Form and the Report is sent as PDF to the ‘to address’ given there. E.g.: the mail comes with the name AXUSConfigurationAlerts
4.21.2  Method 2: In Purchase Order
         Open Purchase order and right click. Email PO.
4.21.3  Method 3: From Report Order
•	Report Order -> Print Menu -> Display any Invoice -> click Preview
•	Click on Email Exports.
4.21.4  Method 4: In: Repair Order Parts
•	Repair Order -> Repair Lines -> Parts -> Purchase Order ->Parts Order. 
•	Select any item and it shows Edit Purchase Order form which has Email PO button.
4.21.5  Method 5: Customized Labels and Letters
•	Reports -> Letters and Labels and click on new. It shows a newly for us to customize form with the data like company name and other details available at right side and this format is exactly sent to the customer.

 

Hence these are the places where Mail of the reports can be sent directly to the clients.
4
9.	Product Support and Maintenance

9.1 JIRA Process
      There are 2 JIRA boards for One Maaco 
9.1.1 Product Board
Tickets are created or taken from backlog in the Product board. We have a dedicated backlog to create, prioritize, and select work for development. 
9.1.2 Scrum board

Combined CRS Dallas Board for OneMaaco and Autowatch is Created and the sprints are started from this board. 

9.2 Sprint Grooming
•	The tickets that are to be worked on are selected in the Sprint grooming meeting. This meeting is carried out every two weeks with the Product owner and the QA team. 
•	The tickets are selected from Backlog
•	If more research or data needs to be collected for the ticket, it is moved to Ready for grooming.
•	Once it is groomed, it is moved to Groomed and when it is ready to work on - To Do.
•	It is then moved into the Kanban board.
9.3 Sprint Planning
•	This meeting is conducted every two weeks
•	This is done at the last day of the current sprint to plan for the next sprint 
•	The story points are assigned to tickets in this meeting 
•	The basis for Story points is the complexity and the time it will take to complete the ticket
•	A fix version is assigned to the ticket – which will be the upcoming sprint
9.4 Sprints
•	A sprint lasts 2 weeks 
•	They are named from A-Z along with the year name
•	It is important to ensure predictability for the sprint i.e., to complete the tickets assigned for the sprint
•	The tickets to be worked on is decided in the sprint planning meeting 
9.5 Tickets
•	A ticket usually has a title that defines the task and a ticket number to identify the ticket
•	It has a description of the issue, bug or story 
•	Screenshots may also be attached to indicate the changes or errors
•	The ticket is assigned with story points that indicate the difficulty of the ticket
•	Once the ticket is complete, a comment is placed on it indicating completion or challenges faced if any.
•	The fix version will be the closest deployment schedule 
 
Ticket Life Cycle
•	The ticket is always in To Do state before work is started on it 
•	Once the work is started on the ticket, it is moved to In Progress
•	Once the work is complete, it is put into Ready for Testing and assigned to QA for testing
•	When QA is working on it, it goes to In Testing
•	Once the testing is complete, if no bugs are found, it is moved to In Acceptance
•	Else it is moved back to In progress and the developer can start reworking on it
•	If the ticket is In Acceptance, the Product owner reviews it and marks it as Resolved
9.6 NOC Process
•	For P1 and P2 incidents we will receive incident updates from NOC-NA@solera.com to the distribution list DL-NOC-Incident-Claims-NA DL-NOC-Incident-Claims-NA@solera.com
•	The email will have details like incident updates, ticket id and other details about the incident.
 

•	And NOC calls will be initiated for P1 and P2 incidents. We will receive an email regarding the call details.

 

9.7 Notification Emails received by Development team

•	Maaco WSBR report email.
 


•	Axus configuration alert emails.
 

