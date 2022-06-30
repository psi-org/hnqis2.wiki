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

This User Manual documents the functionalities available on the app in the latest stable version: **v1.4.0**. 
# <a name="Navi"> Navigating through the app </a>

# <a name="HS"> Home Screen  </a>

The main screen of the ***Program Config App*** allows users to execute different actions over the programs to which they have access to, as well as the opportunity to create new Programs in two categories: standard **Tracker** programs or **HNQIS 2.0 checklist** programs.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview.png">
<p style="margin-bottom: 1em;" align="center"><em>Programs listing screen (Home screen)</em></p>

## Navigation bar

At the top of the screen a **Navigation bar** is displayed with three main components: the *Navigation breadcrumbs*, *Add Program* button and the *Settings menu*.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-navigation-bar.png">
<p style="margin-bottom: 1em;" align="center"><em>Navigation bar in the Home screen</em></p>

### **Navigation breadcrumbs**
This section displays the route (or trail) to the current view/page and allows to navigate back to previous pages. (while in the Home screen only the "Home" breadcrumb is displayed)  

### **Add Program button**
This feature allows the user to create new Programs in the current DHIS2 instance. Both Tracker and HNQIS 2.0 programs can be configured by selecting the Program Type in the New Program Form displayed in a pop-up window.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form.png">
<p style="margin-bottom: 1em;" align="center"><em>New Program Form displayed in a pop-up window after clicking the Add Program button</em></p>

The required fields in this form are:
- **Program Type**: Currently the PCA supports the creation of *Tracker Programs* and *HNQIS 2.0 Programs*.
- **Program Data Element Prefix:** Used to avoid conflicts with the metadata generated automatically by the PCA. This prefix should be meaningful and related to the Program, and also must be unique in the DHIS2 server.
- **Program Name:** Name assigned to the Program.
- **Program Short Name:** Short version of the Program Name, sometimes created replacing words with acronyms.
- **Tracked Entity Type:** The Tracked Entity Type that will be assigned to the Program. This field is disabled while creating HNQIS Programs.

#### **Tracker Programs Creation**

If the Program Type is selected as *Tracker Program*, the *Tracked Entity Type* dropdown will be enabled and a new set of fields will appear:
- **Category Combination:** Only the Category Combinations for the *Attribute* Data Dimension type and available to the user will be displayed. Leaving this field empty will assign the *default* Category Combination.
- **Program Tracked Entity Attributes:** These represent additional attributes that can be assigned to the program besides the ones linked to the selected Tracked Entity Type. All the Tracked Entity Attributes available to the user will be displayed.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-tracker.png">
<p style="margin-bottom: 1em;" align="center"><em>New Program Form displaying additional fields for Tracker Programs</em></p>

A possible configuration would be the following:

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-tracker-filled.png">
<p style="margin-bottom: 1em;" align="center"><em>Configuration of a new Tracker Program</em></p>

Submitting this form creates the new Program in the server and filters the Programs List to highlight it.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-tracker-program-created.png">
<p style="margin-bottom: 1em;" align="center"><em>New Program displayed in the Programs List of the PCA</em></p>

> **NOTE:** As the program was created with no Icon or Color, a default combination of the DHIS2 Icon and Color is displayed for the program instead. This can be customized while creating or editing programs in the PCA.

#### **Program Appearance Customization**
Any Program also has the option to select an Icon and Color to identify it.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-icon-color.png">
<p style="margin-bottom: 1em;" align="center"><em>Add Icon and Select Color buttons available for both Tracker and HNQIS Programs</em></p>

By clicking the *Add Icon* button a new pop-up window appears displaying all the icons available in the current DHIS2 server. 

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-icon-picker-all.png">
<p style="margin-bottom: 1em;" align="center"><em>Icon Picker pop-up window displaying all the available icons in the server</em></p>

Those icons can also be filtered by type: *All*, *Positive*, *Negative* and *Outline*. Those filters can also be combined with a name filter using the *Search bar* in the upper-right corner of the window.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-icon-picker-filtered.png">
<p style="margin-bottom: 1em;" align="center"><em>Icon Picker displaying only Negative type icons related with "pills"</em></p>

Icons can then be selected for the program. After selecting one of the options, the selected icon is highlighted and the *Select Icon* button is enabled. Clicking on it closes the pop-up window and displays a preview of the icon for the program. Icons can be changed by clicking the *Add Icon* button again or removed by clicking the red icon on the right of the *Add Icon* button.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-selected-icon.png">
<p style="margin-bottom: 1em;" align="center"><em>Selected icon preview in the New Program Form</em></p>

The color of the program can also be changed by clicking the *Select Color* button. 

After clicking the button, a color picker will appear where a color can be selected by clicking the desired color or dragging the color selection. The picker also supports color inputs by using HEX color codes.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-color-picker.png">
<p style="margin-bottom: 1em;" align="center"><em>Program Color Picker feature</em></p>

After selecting a color, it is automatically applied to the selected icon (only the color is displayed if there is not icon selected). The color can be removed bi blicking the red icon on the right of the *Select Color* button.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-color-icon-selected.png">
<p style="margin-bottom: 1em;" align="center"><em>Color and Icon Selected</em></p>

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-color-selected.png">
<p style="margin-bottom: 1em;" align="center"><em>Icon removed and Color Selected</em></p>

#### **HNQIS 2.0 Programs Creation**

If the Program Type is selected as *HNQIS 2.0*, the *Tracked Entity Type* will automatically be selected as *Assessment HNQIS* and a new set of fields will appear:
- **Use Competency Class:** This field will determine if the program will include Competency Classes assignment depending on the Assessment Score.
- **Program Health Area:** This field is required and is used to identify the Health Area to which the HNQIS Program is related.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-hnqis.png">
<p style="margin-bottom: 1em;" align="center"><em>Icon removed and Color Selected</em></p>

A possible configuration of a HNQIS 2.0 program including Icon and Color customization would be the following:

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-new-program-form-hnqis-filled.png">
<p style="margin-bottom: 1em;" align="center"><em>Configuration of a new HNQIS 2.0 Program</em></p>

Submitting this form creates the new HNQIS 2.0 Program in the server and filters the Programs List to highlight it.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-hnqis-program-created.png">
<p style="margin-bottom: 1em;" align="center"><em>New HNQIS 2.0 Program displayed in the Programs List of the PCA</em></p>


### **Settings Menu** 
Within this menu users can find the following options:

- *About PCA*: displays a pop-up window with relevant information about the application and the DHIS2 server where the app is being used.
  
- *HNQIS 2.0 Status*: as the app can be used to configure HNQIS2 checklists, this pop-up window shows the installed version of [*HNQIS2 Metadata Package*](). If the package has not being installed, is out of date or is corrupt (missing essential elements), the user will be able to install  it from here.
  > NOTE: Special authorities are required for installing this metadata package.  

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-about-pca.png">
<p style="margin-bottom: 1em;" align="center"><em>About PCA pop-up window displaying the current server and metadata status</em></p>

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-about-hnqis.png">
<p style="margin-bottom: 1em;" align="center"><em>HNQIS 2.0 Status pop-up window displaying the current HNQIS2 Metadata status</em></p>

## Program Listing
A list of all the programs to which the user has access to are displayed in alphabetic order. The list has a pagination functionality that allows the user to navigate between the results pages and also change the page size in order to see more or less results per page. 

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-pagination.png">
<p style="margin-bottom: 1em;" align="center"><em>PCA pagination controls</em></p>

Programs can also be filtered by typing a *UID*, *Name*, *Short Name* or *Code* in the Search bar on top of the Programs List and then clicking the *Search* button.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-filtered-list.png">
<p style="margin-bottom: 1em;" align="center"><em>PCA pagination controls</em></p>


Every Program has a three-dot menu on the far right that contains five menu options: *Edit Program*, *Sharing Settings*, *Assign Organisation Units*, *Export JSON Metadata* and *Delete Program*.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-three-dot.png">
<p style="margin-bottom: 1em;" align="center"><em>Three-dot Menu displaying all the options for each program</em></p>

### **Edit Program**  
  Displays a form pre-filled with the selected program properties such as name, short name, icon and others. These properties can be edited (or removed where applies) and saved into the server.







### **Sharing Settings**  
  This interface allows users to define access privileges related to the Program to *Users* and *User Groups*. If the user posseses the required permissions of the Program, the sharing settings associated with the Program can be updated in several ways. 
  To update the program sharing settings, click on the "Sharing Settings" option in program menu.

  <img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-sharings-option.png">
  <p style="margin-bottom: 1em;" align="center"><em>Sharing Settings option located in the three-dot menu for every Program.</em></p>

  After selecting this option, the *Sharing Settings Dialog* will appear.
  
  <img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-sharings-popup.png">
  <p style="margin-bottom: 1em;" align="center"><em>Sharing Settings pop-up window.</em></p>

  The window contains the following elements:
  1. Name and creator of the selected Program.
  2. List of Users and User Groups who have access to this program. It also displays the permissions that each user has. 
  3. Permissions list for each User and User Group. This section allows for quick editing of the current permissions in the program. 
     - When clicking the **permission icon** a menu is displayed where new permissions can be selected. 
     - When clicking the **X** icon, the permission is removed from the Program.

  <img style="margin-top: 1em; min-width: 100%;" src="./media/pca-programs-overview-sharings-permissions-menu.png">
  <p style="margin-bottom: 1em;" align="center"><em>Permissions menu displayed when changing the sharing settings of Users and User Groups.</em></p>

  4. Add users and user groups: If the user needs to add new user / user group. Then user can start entering the name. The System will start auto suggesting the users / user groups. User also need to select the permission they want to provide this user/ user group and then at the end, need to click 'Assign' to assign them the access.
  5. Overwrite Existing Behavior: If this checkbox is selected, the system will remove all the other permission and replace them with the selected users/ usergroups and their corresponding permissions. Whereas, if it is not selected, the users/usergroups will be appended with the existing list.
  6. Apply the settings: User can either apply this sharing settings, just to the Program Level, or Program and Program Stages or Program, Program Stages and Data Elements level. User can select the required level by selecting the dropdown arrow in the button.<br/>
  ![image](https://user-images.githubusercontent.com/2901204/172942042-88faa480-3b06-40c4-823c-38c64d612677.png)
  <br/>
  > Note: Unlike DHIS2, here user need to click 'Apply' to save all the changes that were made.
  
### **Assign Organisation Units**  
  Users can assign organisation units to the program thru this interface. To assign organisation units, click on the "Assign Organisation Units" option in program menu.<br/>
  ![organisation_unit assignment](https://user-images.githubusercontent.com/2901204/172945004-5358d83f-6bdf-4d44-9c35-ccee6719091d.png)
  <br/>
  After selecting this option a "Organisation Unit Assignment" Dialog box will appear.<br/>
  ![org_unit_dialog_box_label](https://user-images.githubusercontent.com/2901204/172945197-c9e27ebd-4970-4e10-b1fb-ca1f3361ea66.png)
  <br/>
  1. Organisation Unit Search: User can search for the desired organisation units by display name and the result will be populated in Organisation Unit Tree (2).
  2. Organisation Unit Tree: This pane will display the organisation unit tree to which the user has got the access. User can select the checkbox corresponding to the organisation unit to assign program to the organisation unit. 
  3. Select & Deselect Organisation Units: User can select/deselect organisation units based on the org unit level or org unit group.
  4. Same as 3
  5. Actions: Once the user has made the desire changes, they can apply those assignment by clicking 'Apply' button.

### **Export JSON Metadata**  
  User is allowed to export current configuration for the selected program by downloading a JSON file. The downloaded file contains the necessary structure for the program to be imported on any other DHIS2 server.
  > NOTE: <u>Sharings settings</u> and <u>organisation units</u> **are not included** in the exported JSON file.
  
### **Delete Program** [*WIP*]


<img style="margin-top: 1em; min-width: 100%;" src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Programs%20menu.png">


<img style="margin-top: 1em; min-width: 100%;" src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Export%20in%20menu.png">

After selecting the option a small window will appear for generating the necessary file:

<img style="margin-top: 1em; min-width: 100%;" src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Export%20file%20generation.png">

When the process is done you'll be notified. You'll be able to download your file by clicking "Download Now" or cancel the process by clicking "Close".

<img style="margin-top: 1em; min-width: 100%;" src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Download%20ready.png">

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

<img style="margin-top: 1em; min-width: 100%;" src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Program%20stages.png" width="720" height="240">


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

<img style="margin-top: 1em; min-width: 100%;" src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/assessment%20stages.jpeg" width="720" height="240">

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