# Table of content
* <a href="#About"> About</a>
* <a href="#Navi"> Navigating through the app </a>
* <a href="#HS"> Home Screen </a>
* <a href="#PDV"> Program Details View </a> 
* <a href="#PSV"> Program Stage View </a>
* <a href="#Template"> Using the Template </a>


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

## <a name="Template"> Using Excel templates </a>

### Template Content
This template uses four type of elements defined by the value selected in the "Structure" column. The possible values are listed below:

* **Section:** Every row under a section corresponds to that section until a new one is found.

* **label:** The row will be treated as a label.

* **question:** The row will be treated as a question.

* **score:** The row will be treated as a score.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/4%20types.jpeg" width="720" height="240">

* When the user download the excel template will see there are many sections and right above each section the data elements that belongs to this section.
* To add another Section the user only will have to add a new row ( Is very important to remark that an **entire row** needs to be added ) right below of the previous section last Data Element.
     * For a new section user have to select "Section" on the Structure ( B ) column.
     * Then write a form name that will be the name displayed for the new section.
* To add a new Data Element you have to find the right position where you want it and add a new **entire** row right below.
     * For a new DE the user will have to select between a **label** or **question**
     * If "label" is selected by the user only will have to fill the form name 
     * If the option selected is "question" User will have to fill the form name and others fields 
     1. The critical and compulsory columns by default are going to be filled with "No". If the question is compulsory indicates that the user will not be able to complete the assessment until this questions has been answered. A critical question means that this questions will count for the calculated score.
     2. The value type field is going to define what kind of response is the system expecting to recieve from the user.
     3. The user will be able to fill the option set with options set previously created on DHIS.
     4. Legend field allows the user to choose if he wants to apply some color for "correct" or "incorrect" answers. Also will be created on DHIS.
     5. Numerator and Denominator columns will be filled with 1.  
     6. Compositive indicator Field is the order of the questions for example if your listing the First Section ( Section 1) Data Elements this will star at 1.1 and ends in 1.x .
     7. Parent questions field  is going to be the way for user decide the hide/show logic for some questions. User will have to select for the parent question the value of the "Parent question" **Column A** and put it in the Parent questions **Column L** of the Child question.
     8. Answer value field will be filled by user with the options that expects to recieve in the parent question for showing the child question.
     9. Feedback text and descriptions fields should be filled by user for example when you want to display some text above the DE to do some reminder or something you fill the "Feedback" and the description is for the configuration side ( Description will not be displayed on the app).

* Under the "Scores" section user will be able to add a new score.
     * To add a new score select the position where you want to insert it and add a new row.
     * Select on the column B " Score" And fill the form name and the compositive score.


### Exporting a pre-filled template
 * You can always download an existing template to work on it like a excel template just have to click on "Download template" and you will be able to open it on Excel.
* Use the information above to work on this template.

### Importing a template
* Once the user have done all the changes on the Excel file will have to save them. 
* Then click on the "Import template" button and select your file.
* When you have selected your program will see a dialog box with all the created, updated and deleted elements.
* Click on confirm , double check that everything is as you expected and then **Only if everything is looking fine**. Click on validate and save and then set up program.


# FAQ