# Table of content
* <a href="#About"> About</a>
* <a href="#Navi"> Navigating through the app </a>
* <a href="#HS"> Home Screen </a>
* <a href="#PDV"> Program Details View </a> 
* <a href="#PSV"> Program Stage View </a>



# <a name="About"> About </a>
The Program Config App is about to replace the old way to create, update and delete HNQIS programs from DHIS servers. 

The user manual section purpose is to clarify the way this actions are going to be possible. 
# <a name="Navi"> Navigating through the app </a>



# <a name="HS"> Home Screen  </a>

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Navigating%20through%20the%20app.jpeg" width="680" height="240">


* In the green rectangle user will find a control menu to navigate between pages also will be able to visualize the number of programs that are being displayed on the current page.

* Orange rectanlge al the right top is going to allow the user to add a new program directly from the app.
* Blue rectangle is the "Home button" that allows the user to come back to this page from any other app stage.

## Program Listing
* When the user enters to the Config Web App by default will see a program list of all the "HNQIS2" programs existing on DHIS as we can see in the big red rectangle of the image above.

* Each program has a menu that contains three additional features: Edit Program, Export JSON Metadata and Delete Program. That menu can be opened by clicking on the three dots icon on the right of each program.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Programs%20menu.png" width="720" height="auto">

### Edit Program
Feature not yet implemented.

### Export JSON Metadata
The Program Config App, since version 1.3.0, allows you to export any programs you have access to. This export downloads every necessary configuration for the program to be imported on any server (even if the server is a new installation). To download the program's metadata click on the "Export JSON Metadata" option in the program menu.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Export%20in%20menu.png" width="720" height="auto">

After selecting the option a small window will appear generating the necessary files:

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Export%20file%20generation.png" width="720" height="auto">

When the process is done you'll be notified that your file is ready. You'll be able to download your file by clicking "Download Now" or cancel the process by clicking "Close".

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Download%20ready.png" width="720" height="auto">

After clicking "Download Now", the file will be downloaded using your browser. The file will be named *<your program name>.json*.

Now you're ready to import it on any server! Remember that the program is exported without any Organisation Units or User Groups assigned, so everything will be public.

**IMPORTANT:** Don't forget to assign any sharing options on the Program, Data Elements, Tracked Entity, etc. on the destination server.

### Delete Program
Feature not yet implemented.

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



# FAQ