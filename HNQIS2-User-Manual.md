## <a name="top" > Content </a>

In the User manual section you will find:
* [Setting Up 2.0 Checklists](#SettingUpH2) 
* [Using HNQIS 2.0 Checklist - Tracker Capture App](#UsingH2Tracker)
* [Using HNQIS 2.0 Checklist - Android App](#UsingH2Android)
  * [ Login Screen ](#Login)
  * [ Home Screen ](#Homescreen)
  * [ Settings Screen ](#settings)
  * [ Create Assessment ](#Create)
  * [ Review Feedback ](#Feedback)

# <a name="SettingUpH2"> Setting Up 2.0 Checklists </a>
WIP
# <a name="UsingH2Tracker"> Using HNQIS 2.0 Checklist - Tracker Capture App </a>
WIP
# <a name="UsingH2Android"> Using HNQIS 2.0 Checklist - Android App </a>
## <a name="Login"> Login </a>
The login screen will have server: https://data.psi-mis.org but user always will be able to change to any other server.
* Write the user and passwords fields an click on log in button.
* Wait for metadata sync.
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Login%20Fork.jpeg" alt="Fork Login" width="420px" height= "380px">

<a href="#top"> Go to the top </a>

## <a name="Homescreen"> Home Screen </a> 
When the sync finishes user will see the list of all programs 
* HNQIS programs and RDQA programs will be displayed.
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/home%20screen.jpeg" alt="Fork Login" width="300" height= "568">

* At the right top screen user will be able to filter this programs list.
     * Filter is going to be splited into " Filter by date " and " Filter by data status "
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/home%20screen%20filter.jpeg" alt="Fork Login" width="300" height= "568">

* At the left top part of the screen a burguer menu will be displayed if user select this menu will see the home screen menu this contains functionallity as: settings, about and log out.
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/home%20screen%20menu.jpeg" alt="Fork Login" width="300" height= "568">

<a href="#top"> Go to the top </a>

## <a name="settings"> Settings menu </a>
When the user select this option will be allow to: 
* Sync data
* Sync configuration
* Sync parameters
* See the reserved values
* Open log sync erros
* Delete the local data
* Restore the app data and local configuration.

For more information about this features you can visit [this](https://docs.dhis2.org/en/use/android-app/settings.html) page.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/setting.jpeg" alt="Fork Login" width="300" height= "568">

<a href="#top"> Go to the top </a>

## <a name="Create"> Creating an assessment on the DHIS2 Android App </a>
  
Here you can find a detailed guide about adding a new assessment on the DHIS2 Android app by following the next steps users won´t have any trouble adding their HNQIS2 or RDQA registers.

* When the user select one program he will be able to see a another list of enrollments. 
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/searching%20assessment.jpeg" alt="Fork Login" width="300" height= "568">

* For adding a new one user have to click on the search icon and select one date if there´s no enrollments that date an empty screen is displayed and the " Add " icon will appear.
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/adding%20assessment.jpeg" alt="Fork Login" width="300" height= "568">

* Once the user clicked the add button the next screen is going to be displaying the enrollment details and the attributes. To proceed just select the Save icon.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/adding%20assessment%20details.jpeg " alt="Fork Login" width="300" height= "568">

* Once the user has complete the enrollment, will be able to create a new assessment selecting the stage and click on add new.

* Inside of the assessment, complete all the mandatory questions if you want to finish and complete the assessmente otherwise only finish option will be able 
* If you scrol down save icon will appear on the right bottom screen.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/saving%20the%20answers.jpeg" alt="Fork Login" width="300" height= "568">

* When the assessment has been completed you can see reflected on the previous screen 
<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/assessment%20visualization.jpeg" alt="Fork Login" width="300" height= "568">


<a href="#top"> Go to the top </a>

## <a name="Feedback"> Feedback Tab ( Only available on Android Fork ) </a> 

* User will be able to visualize the assessment feedback by clicking on the three dots of the right top screen and then select feedback.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Feedback.jpeg" alt="Fork Login" width="300" height= "568">

* Feedback contains all the results of the assessment, failed and succeded questions.
* User will be able to filter by mandatory or non mandatory questions.
* The show only failed questions selector makes that feedback only show the "Failed" questions as his name indicates, but for that happen the program questions must have "Legend" attribute previously configured. Otherwise nothing will be displayed.
* Sharing icon is use to send the result of the assessmet to another person selecting the preferred method.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/inside%20the%20feedback.jpeg" alt="Fork Login" width="300" height= "568">

<a href="#top"> Go to the top </a>

# Local Analytics

## Home

Going back to the home when you find the list of programs, you also will find at the bottom a button to display the analytics page.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Home.png" alt="Analytics - Home" width="200px" height= "380px">

<a href="#top"> Go to the top </a>

## Analytics Page

On the analytics page, it is possible to find the different groups of visualization at the top and below this the visualization section

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Analytics%20Page.png" alt="Analytics Page" width="200px" height= "380px">

<a href="#top"> Go to the top </a>

### Chart Options

When the three dots at the upper right side of a chart is clicked a menu will be displayed showing three options:

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Chart%20Options.png" alt="Chart Options" width="200px" height= "380px">

* View as Table: this option converts the chart into a table showing the same data.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Chart%20Options%20-%20View%20as%20Table.png" alt="Chart Options - View as Table" width="200px" height= "380px">

* Period Filter: this option allows to filter the chart by an specific period (daily, weekly, monthly, yearly, and other).

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Chart%20Options%20-%20Period%20Filter.png" alt="Chart Options - Period Filter" width="200px" height= "380px">

* OrgUnit Filter: this option allows to filter the chart by an specific organization unit.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Chart%20Options%20-%20OrgUnit%20Filter.png" alt="Chart Options - OrgUnit Filter" width="200px" height= "380px">

<a href="#top"> Go to the top </a>

### Table Options

When the three dots at the upper right side of a table is clicked a menu will be displayed showing five options:

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Table%20Options.png" alt="Table Options" width="200px" height= "380px">

* View as Bar: this option converts the table into a bar chart showing the same data.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Table%20Options%20-%20View%20as%20Bar.png" alt="Table Options - View as Bar" width="200px" height= "380px">

* View as Line: this option converts the table into a line chart showing the same data.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Table%20Options%20-%20View%20as%20Line.png" alt="Table Options - View as Line" width="200px" height= "380px">

* View as Value: this option converts the table into a bullets chart showing the same data.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Table%20Options%20-%20View%20as%20Value.png" alt="Table Options - View as Value" width="200px" height= "380px">

* Period Filter: this option allows to filter the chart by an specific period (daily, weekly, monthly, yearly, and other).

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Table%20Options%20-%20Period%20Filter.png" alt="Table Options - Period Filter" width="200px" height= "380px">

* OrgUnit Filter: this option allows to filter the chart by an specific organization unit.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/H2%20Analytics%20-%20Table%20Options%20-%20OrgUnit%20Filter.png" alt="Table Options - OrgUnit Filter" width="200px" height= "380px">

<a href="#top"> Go to the top </a>

From 2.5 versions
Link to setup (HNQIS2 analytics chapter)