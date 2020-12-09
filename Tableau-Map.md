Learn how to connect to data, create data visualizations, present your findings, and share your insights with others.
This tutorial walks you through the features and functions of Tableau Desktop version 2020.3. As you work through this tutorial, you will create an interactive map view in a Tableau workbook. 

First you will need to download Tableau desktop using the following link: https://www.tableau.com/products/desktop/download. This link provides access to a 14-day free trial, however for long term purposes Tableau does offer donated licenses for small non-profits. You can use the following link to request a [donated license](https://www.tableau.com/foundation/license-donations): 

## Step 1: Connect to your geographic data
The first thing you see after you open Tableau Desktop is the start page. Here, you select the connector (how you will connect to your data) that you want to use.

The start page gives you several options to choose from:

A. **Tableau icon**. Click  in the upper left-hand corner of any page to toggle between the start page and the authoring workspace.
B. **Connect pane**. Under Connect, you can:

Connect to data that is stored in a file, such as Microsoft Excel, PDF, Spatial files, and more.
Connect to data that is stored on a server, such as Tableau Server, Microsoft SQL Server, Google Analytics, and more.
Connect to a data source that you’ve connected to before.

In the Connect pane, under To a file, click Microsoft Excel -  to upload and connect to the the map data that is saved on your local PC which in this case is WCL_map_data_points.
Once you have uploaded the map data your screen will transition to the Data Source page, and it is where you can prepare your location data for use in Tableau.

For more information about the Data Source page and some of the tasks you can perform while on it, see the topics in the [Set Up Data Sources ](https://help.tableau.com/current/pro/desktop/en-us/datasource_prepare.htm)section.

## Step 2: Format your geographic data in Tableau

After you set up your data source, you might need to prepare your geographic data for use in Tableau. Not all of these procedures will always be necessary to create a map view, but it's important information to know when it comes to preparing geographic data for use in Tableau.

Depending on the type of map you want to create, you must assign certain data types, data roles, and geographic roles to your fields (or columns).

**To change the data type of a column:**

On the Data Source page, click the data type icon (the globe) for Postal Code and select String. In a similar fashion for Location and Date select String, and for Infraction fee select Integer (whole number).

**To assign or edit a geographic role:**

On the Data Source page, click the globe icon.

Select Geographic Role, and then select a role that best matches your data.

For example, in this case, the Country column does not have a geographic role assigned to it, so the Country/Region geographic role is assigned. In the same way the State column should be assigned to the the State/Province geographic role. 


To update your workspace and build the map On the Data Source page, click Sheet 1. The fields in the data pane are divided into measures and dimensions. The fields placed in the Dimensions section of the Data pane are often categorical data, such as Date, location, country, state, and postal code while the fields placed in the Measures section of the Data pane are often quantitative data, such as infraction fee. 


## Step 3: Create a geographic hierarchy 
Now that you are in the worksheet space, you can create geographic hierarchies. This is not required to create a map view, but creating a geographic hierarchy will allow you to quickly drill into the levels of geographic detail your data contains, in the order you specify.

**To create a geographic hierarchy:**

In the Data pane, right-click the geographic field, Country, and then select Hierarchy > Create Hierarchy.
In the Create Hierarchy dialog box that opens, give the hierarchy a name, such as Mapping Items, and then click OK.

At the bottom of the Dimensions section, the Mapping Items hierarchy is created with the Country field.

In the Data pane, drag the State field to the hierarchy and place it below the Country field, and then place the Postal Code beneath the State field. 

## Step 4: Build a basic map

Now that you have connected to and joined your data, formatted your data, and built a geographic hierarchy, you are now ready to start building your map. You will start by building a basic map view.

In the Data pane, double-click Country.

The Country field is added to Detail on the Marks card, and Latitude (generated) and Longitude (generated) are added to the Columns and Rows shelves. A map view with one data point is created. Since a geographic role is assigned to Country, Tableau creates a map view. To create a more detailed map view based on infraction feeds, you will manually drag State, Postal Code, and Infraction Fee from the Data pane to Detail on the Marks card.

To add more visual detail to your map you can click Map on the taskbar and then click Map layers. You click to ad streets, highways, and road as well as subway and train stations to make your map look more realistic and aesthetically pleasing. 

## Step 5: Embed map on website using Tableau Public

First you will need to create a Tableau Public account using the following link: https://public.tableau.com/en-us/s/
This platform is a free data visualization software. After signing up go back to Tableau Desktop and on the main taskbar click Server and then hover to Tableau Public which is where you will save the current worksheet to Tableau Public. Before you can save, you will have to login in with your Tableau Public account credentials. 

Once the workbook has been saved and we can see the live dashboard in Tableau Public we can then copy the embed code by clicking on the **Share button**
and then paste it onto the webpage which currently is located as: include folder ----> portfolio.html ----> Map Box temporarily here










