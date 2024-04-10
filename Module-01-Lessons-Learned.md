Welcome to the BID330A-Data-Management-Maintenance-and-Reporting wiki!

Welcome to the BIDD330_Spring2024 wiki!

Felipe Gomez 04/09/2024 BIDD 330A Module 1

Power BI Application Development Introduction: For module 1, we focus on developing a Power BI report that is then uploaded to the Power BI Service in the BIDD 330A Power BI Workspace. The development of this Power BI report was more so to learn the Power BI settings and configurations to properly set up the data model for Power BI and write correct DAX for our visualizations. The process involves many steps, which includes running BIG-IP Edge Client to connect to our data warehouse in SQL Server from Power BI. Once we configure all the correct settings and have our data connections set up, we focus on developing our DAX equations that we use for our visualizations.

The first part of our Power BI application development is to download and run the BIG-IP Edge Client, which is a VPN service provided by University of Washington for us to connect to our SQL Server database. Once this is established, we will get something that looks similar to the screenshot below:

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/3f3990f4-441a-4c72-b58c-341aec4443ca)

We then turn our attention to Power BI, where we create a new report and focus on connecting to our sql server database that we now have access to. This SQL Server database, called Black_Unemployment contains our Dimension and Fact tables that we will use for our Power BI report. We can obtain this by selecting “Get data” from our Data tab in our Ribbon and select the option for “SQL Server”. This is where we enter our SQL Server name, which is “uwc-studentsql.continuum.uw.edu\uwcbiddsql”. Once this is entered we can then enter our credentials, which is based on our username and password provided to us by University of Washington. Once this is configured, we then are able to select the databases and tables we want to select to import into our data model. At this point, we focus on importing the correct Dimension and Fact tables into our data model. We also have to remember that one of our fact tables is coming from a View “vw_Fact_Covid_2023” in our Black_Unemployment database. After selecting our 5 dimension and fact tables, we focus on transforming our data in Power BI to inspect our data. Below I provide screenshots of our process of configuring our data model. The first screenshot illustrates the settings we configure to connect to our SQL Server database. The second screenshot focuses on the navigation to select our data, and our last screenshot illustrates the interface we receive when we successfully load our data into our data model.

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/7653a23b-587c-45dc-b349-e5362d6451c9)

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/6cdcddd3-e19d-40b6-80b6-1c60b2b91074)

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/10c612b1-cc36-4a62-b0f5-f3d49bd58a3c)

After we close and load our data from Power Pivot, we then focus on setting up our data model, where we establish our connections between our fact tables and dimension tables. Below is a screenshot of our final data model:

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/d11bcf52-ceac-4e64-a328-f43cf44cc357)

Now that we have our data model set up and configured, we can create our Measures table to develop all of our DAX code that we use for our reports. An example of what our solution report looks like which includes an illustration of our DAX code is as follows:

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/029ed582-688f-4471-b3a7-794ed0725fe1)

We create 3 total reports for our final Power BI report solution, which is displayed by the 3 tabs in the screenshot above: “Answer_HW1”, “Server Credentials”, and “Model”. After we develop our data model, we Publish our report to our Workspace in the Power BI Service. The location of this Power BI app is: [BIDD330 HW1 fdgomez - Power BI](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/469e98aa-6209-493d-b1a7-9ff7928d4d43/ReportSection?experience=power-bi) (https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/469e98aa-6209-493d-b1a7-9ff7928d4d43/ReportSection?experience=power-bi). Below is what our interface looks like when we are getting ready to publish to our workspaces.

![image](https://github.com/Phillips094/BID330A-Data-Management-Maintenance-and-Reporting/assets/55573693/eea9c437-db0b-4d48-bee4-3399e89274b1)

Summary: Developing our Power BI report requires many steps. This does not even include the data engineering to even clean up and transform our data. This only included connecting to our data sources and developing our Power BI report properly. The hardest part is always the foundation, which is our data model and DAX code. Everything else comes easily once everything is configured properly.
