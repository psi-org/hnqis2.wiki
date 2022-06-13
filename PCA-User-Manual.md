# Table of content
* <a href="#About"> About</a>
* <a href="#Navi"> Navigating through the app </a>
* <a href="#HS"> Home Screen </a>
* <a href="#PDV"> Program Details View </a> 
* <a href="#PSV"> Program Stage View </a>



# <a name="About"> About </a>
The Program Config App allows users to create, update and delete HNQIS programs from within a DHIS instance. As of April 2022, not all functions are available. This page is updated frequently.

The user manual documents the functionality available on this app. 
# <a name="Navi"> Navigating through the app </a>

<img src="./pcaUserManualMedia/1655145478903.png">

# <a name="HS"> Home Screen  </a>

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Navigating%20through%20the%20app.jpeg" width="680" height="240">


* In the green rectangle user will find a control menu to navigate between pages also will be able to visualize the number of programs that are being displayed on the current page.

* Orange rectangle al the right top is going to allow the user to add a new program directly from the app.
* Blue rectangle is the "Home button" that allows the user to come back to this page from any other app stage.

## Program Listing
* When the user enters to the Config Web App by default will see a program list of all the "HNQIS2" programs existing on DHIS as we can see in the big red rectangle of the image above.

* Each program has a menu that contains three additional features: Edit Program, Export JSON Metadata and Delete Program. That menu can be opened by clicking on the three dots icon on the right of each program.

<img src="https://raw.githubusercontent.com/psi-org/hnqis2/main/Images/Programs%20menu.png">

### Edit Program
Feature not implemented yet.

### Sharing Settings
This interface allow users to define users and user groups access privilege related to the program. If the user has got required permission to update the program, then user will be able to update the sharing settings associated with the program. 
To update the program sharing settings, click on the "Sharing Settings" option in program menu.
![sharing_settings_option_menu](https://user-images.githubusercontent.com/2901204/172939258-6c30478a-4c72-462d-b574-c5a41c442874.png)

After selecting this option a "Sharing Settings" Dialog box will appear.<br/>
![sharing_settings_dialog_labeled](https://user-images.githubusercontent.com/2901204/172939323-f62ae601-67c7-469d-ab81-2759f19f02ef.png)
1. Program Information: This section will show the Program Name selected.
2. Creator's Information: This section shows the name of the user who created this program.
3. Access privilege: This section will list users and user groups who have access to this program. It also shows corresponding permission each user have. 
4. Permission Action: This section shows the permission each users have and allow users to change them. The permission icon when clicked will show another option menu where user can select users permission they want to assign to the corresponding user. Whereas, the delete icon when clicked will remove users permission from that program.<br/>
![image](https://user-images.githubusercontent.com/2901204/172940297-b4064609-3c31-4015-bf88-7df97886d486.png)
5. Add users and user groups: If the user needs to add new user / user group. Then user can start entering the name. The System will start auto suggesting the users / user groups. User also need to select the permission they want to provide this user/ user group and then at the end, need to click 'Assign' to assign them the access.
6. Overwrite Existing Behavior: If this checkbox is selected, the system will remove all the other permission and replace them with the selected users/ usergroups and their corresponding permissions. Whereas, if it is not selected, the users/usergroups will be appended with the existing list.
7. Apply the settings: User can either apply this sharing settings, just to the Program Level, or Program and Program Stages or Program, Program Stages and Data Elements level. User can select the required level by selecting the dropdown arrow in the button.<br/>
![image](https://user-images.githubusercontent.com/2901204/172942042-88faa480-3b06-40c4-823c-38c64d612677.png)
<br/>Please Note: Unlike DHIS2, here user need to click 'Apply' to save all the changes that were made.

### Org Unit Assignment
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

### Export JSON Metadata (from v1.3.0)
Allows you to export in a single Json file any listed program. It downloads every necessary metadata for the program to be imported into another DHIS2 server (even if the server doesn't have HNQIS2 base metadata). To download the program's metadata click on the "Export JSON Metadata" option in the program menu.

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