<style>
     .img-title{ margin-bottom: 1em; font-style: italic; width: 1280px; text-align: center; }
     img{ margin-top: 1em; min-width: 1280px; }
</style>

# Table of content
* <a href="#About"> About</a>
* <a href="#Navi"> Navigating through the app </a>
  * <a href="#HS"> Home Screen </a>
    * <a href="#">Program Listing</a>
    * <a href="#">Creating a new program</a>
    * <a href="#">Editing an existing program</a>
    * <a href="#">Apply Sharing Settings</a>
    * <a href="#">Assign Organisation Units</a>
    * <a href="#">Export Program's Metadata as JSON</a>
  * <a href="#PDV"> Program Details View </a> 
    * <a href="#">Program Stages Listing</a> 
    * <a href="#">Add new Program Stage (T)</a> 
    * <a href="#">Edit a Program Stage (T)</a> 
  * <a href="#PSV"> Program Stage Details View </a>
    * <a href="#">Program Stage Sections</a> 
    * <a href="#">Section Data Elements</a> 
    * <a href="#">Sorting sections and data elements - Drag & Drop</a> 
* <a href="#">HNQIS2 Program Elements (H2)</a>
  * <a href="#">*Critical Step Calculations* Section</a> 
  * <a href="#">*Scores* Section</a> 
  * <a href="#">Metadata Validations</a> 
  * <a href="#">Building HNQIS2 Program (Checklist Logic)</a> 
  * <a href="#">Download Program's Template</a> 
  * <a href="#">Import Program's Template</a> 
> NOTE: 
> - Chapters marked with (T) apply to Standard Tracker Programs only
> - Chapters marked with (H2) apply to HNQIS2 programs only


# <a name="About"> About </a>
The Program Config App allows users to create, update and delete Tracker and HNQIS programs from within a DHIS2 instance. As of june 2022, not all functions are available. This page is updated frequently.

The user manual documents the functionalities available on this app. 
# <a name="Navi"> Navigating through the app </a>

# <a name="HS"> Home Screen  </a>

The main screen of the ***Program Config App*** allows users to execute different actions over the programs to which they have access to, as well as the opportunity to start with new Programs in two categories: standard **Tracker** programs or **HNQIS 2.0 checklist** programs.

<img src="./media/pca-programs-overview.png">
<p class='img-title'>Programs listing screen (Home screen)</p>

At the top of the screen a **Navigation bar** is displayed with three main components: the *Navigation breadcrumbs*, *Add program* button and the *Settings menu*.

<img src="./media/pca-programs-overview-navigation-bar.png">
<p class='img-title'>Navigation bar in the Home screen</p>

The **Navigation breadcrumbs** displays the route or trail to the current view/page and allows to navigate back to previous pages. (while in the Home screen only the "Home" breadcrumb is displayed)  

The **Add Program** button allows the user to create a new Program in the current DHIS2 instance.

Under the **Settings Menu** users can find the following actions:

- *About PCA*: displays a pop-up window with relevant information about the application and the DHIS2 server where the app is being used.
  
- *HNQIS 2.0 Status*: as the app can be used to configure HNQIS2 checklists, this pop-up window shows the installed version of [*HNQIS2 Metadata Package*](). If the package has not being installed, is out of date or is corrupt (missing essential elements), the user will be able to install  it from here.
  > NOTE: Special authorities are required for installing this metadata package.  

<img src="./media/pca-programs-overview-about-pca.png">
<p class='img-title'>About PCA pop-up window displaying the current server and metadata status</p>

<img src="./media/pca-programs-overview-about-hnqis.png">
<p class='img-title'>HNQIS 2.0 Status pop-up window displaying the current HNQIS2 Metadata status</p>

## Program Listing
A list of all the programs to which the user has access to are displayed in alphabetic order. The list has a pagination functionality that allows the user to navigate between the results pages and also change the page size in order to see more or less results per page. 

<img src="./media/pca-programs-overview-pagination.png">
<p class='img-title'>PCA pagination controls</p>

Every Program has a three-dot menu on the far right that contains five menu options:

### **Edit Program**  
  Displays a form pre-filled with the selected program properties such as name, short name, icon and others. These properties can be edited (or removed where applies) and saved into the server.

### **Sharing Settings**  
  User (with enough authorities) is allowed to share the program with users and user groups, as well as revoke existing sharings. These settings can be applied in three levels (cascade mode):
  - Program only
  - Program and its program stages
  - Program, program stages and its data elements
  
### **Assign Organisation Units**  
  In the same way as the *sharing settings*, user can assign new organisation units to the program or remove the ones that no longer apply.

### **Export JSON Metadata**  
  User is allowed to export current configuration for the selected program by downloading a JSON file. The downloaded file contains the necessary structure for the program to be imported on any other DHIS2 server.
  > NOTE: <u>Sharings settings</u> and <u>organisation units</u> **are not included** in the exported JSON file.
  
### **Delete Program** [*WIP*]

<img src="./media/pca-programs-overview-three-dot.png">
<p class='img-title'>Three-dot Menu displaying all the options for each program</p>

<br/>

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Programs%20menu.png">


<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Export%20in%20menu.png">

After selecting the option a small window will appear for generating the necessary file:

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Export%20file%20generation.png">

When the process is done you'll be notified. You'll be able to download your file by clicking "Download Now" or cancel the process by clicking "Close".

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Download%20ready.png">

After clicking "Download Now", the file will be downloaded using your browser as ***\<your program name\>*.json**.

Now you can import the file on any server. The program is exported without any Organisation Units or User Groups assigned, so when inmported on the target server everything will have public access by default.

>**IMPORTANT:** Don't forget to assign any sharing options on the Program, Data Elements, Tracked Entity, etc. on the destination server. This includes checking if the users have capture and view access.

### Delete Program
Feature not implemented yet.

## Pagination
* The yellow rectangle contains a useful optionset that allows the user to select how many programs wants to dislpay by page.
# <a name="PDV"> Program Deatails View </a>

## Program Stages in selected program

The program stages listing has the same layout of the programs listing, the main difference is that the stages display a program stage sections count on the far right.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Program%20stages.png" width="720" height="240">


You may also notice that in the PCA menu bar the name of the program appears after **Home**, this is the *Navigation Bar*. You can click on **Home** to return to the programs listing, and it can help you identify which part of the app you're currently in.

After you're familiar with the layout yo can proceed to the Assessment stage of the HNQIS2 program, which you can identify as:

```
<Program Data Element Prefix>_Assessment
```

**Click on the > icon** on the far right to access the stage.

>**NOTE:**
>
>Currently the PCA only allows you to access stages that contain program stage sections, so in this version you won't be able to access the Action Plan section.

# <a name="PSV"> Program Stage View </a>

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/assessment%20stages.jpeg" width="720" height="240">

## Assesment's sections
* The big red rectangle of the image above displays the sections for the previously selected program stage in the order that are going to be displayed when the program is running.
### Sections for Questions
* The section order can be easily modify you just have to follow the next steps.

     1. Choose the section you want to move.
     2. Hold your left click press and drag the section to the new position.
 
### Scores
* The Scores section is contained by the orange rectangle and should not be modified. Is highly recommend keeping it after every other section in the checklist.
### Critical steps calculation
* The critical steps calculation always will contain 3 Data elements : 
     1. Critical Steps.
     2. Non-critical Steps.
     3. Competency Class.

The value assigned to them will be calculated as his name indicates by some program rules.
## Editing assesment
* At this time if you are on the section for program stage screen your will be able to modify the section´s order and DE´s order
* If the user needs to modify the content of any DE. Easily can click on the Right button and maintenance app will open to modify the selected DE.
* If the user made some changes that doesn´t look as expected. Quick reload button ( #5 in the purple rectangle) is the most effective way to get back the original program status.
## Validating data
* Validate or Validate & Save(#1 in the purple rectangle): This button will initally display "Validate", but if you make any changes the button will change to "Validate & Save". This button validates all the metadata in the server (hence the Save when changes are made) used by the program, displaying any errors in a "Validation Errors" section.
## Saving changes
* When the user is having issues with some program he will be able to restart it by a program rules recalculation
* Click on Validate and then the set up program will be enabled.
* The "save" option for the validation button will be enabled when the user had realize any change in the program.
## Recalculate scoring rules
Set up program (**Magic button** #2 in purple rectangle): This button generates all the Program Rules logic configured in the Program and Data Elements. This button is only enabled after the validation has passed.
* Usually this one will be the last step when the user tries to modify any program.

## Excel template
For HNQIS2 programs creation and editing you are going to need the excel template. You can find more information about it on this section [Excel template](https://github.com/psi-org/hnqis2/wiki/PCA:-Template-(Excel))

# FAQ