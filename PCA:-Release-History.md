# Program Config App Version History

## v1.4.0, 1.5.X...
> Release date: ***TBA*** (estimated early June)

### ***Features (TBC/TBD)***
- Editing of any DHIS2 programs (tracker or events) - no just HNQIS
- display of associated program rules (no editing)
- Import and convert HNQIS 1.6 list
- Local Analytics: Generate Prg Indicators and AO for Android Local Analytics
- Global Analytics: Predictors? Prg Indicators? Datasets?
- Matomo analytcis

## v1.3.0
> Release date: ***TBA*** (estimated early May)

### ***Key Features***
- Program export - JSON format, including core HNQIS2 metadata.
- In-app data element management (DHIS2 + HNQIS2 metadata).
- In-app data stage section management.

### ***Detailed Features***
- in-app section management: creation, editing, removing of program sections (WIP)
- In-app data element management (DHIS2 core attributes & HNQIS2 attributes): Creation, editing, adding existing ones, removal of data elements from program (WIP)
- Programs JSON file export functionality: Uses core export api, but removes sharing, and adds legends into a single JSON file. This allows to import a HNQIS program into any DHIS2 server.
- Upgraded UI to Material Design
- The PROGRAM_TYPE attribute is now assigned dynamically based on servers configuration
- Added action notifications to improve UX
- New validations included:
  - Feedback Order gaps
  - Duplicated Feedback Orders

### ***Bug Fixes***
- Removed [C] from critical questions form name when downloading templates
- Fixed Legends assignment when downloading Excel templates and updating programs
- Fixed a bug where the Health Area in the Excel Template Instructions Tab was always assigned to *Family Planning* instead of the real Health Area of the program.
### ***Download***
Program Config App v1.3.0 _(Coming Soon)_


## v1.2.1 (PATCH)
> Release date: April 18th, 2022

### ***Bug Fixes***
- Minor fixes while downloading Excel templates. `(Disabled paging option on API request)`
- Fixed Create New Program UI.

### ***Download***
[Program Config App v1.2.1](#)



## v1.2.0
> Release date: February 21st, 2022

### ***Features***
- Create new program from home screen (HNQIS Program)
- When an error occurs while Setting up programs (magic button), the process will stop and a new Errors Summary section will appear
- The downloaded copy now has the name of the program and the date and time when it was downloaded, for example: **XX HNQIS2 Family Planning Counselling - 2022-02-22 [12h 34m].xlsx**
- New progress indicators are displayed when Setting Up program


### ***Bug Fixes***
- Fixed an issue with the program rules that caused errors when creating an Action Plan event in the HNQIS2 programs
- The download template now downloads only 1 copy of the excel file
- Parent names now are updated correctly when reordering questions/sections in the Program Config App
- Other small fixes

### ***Download***
[Program Config App v1.2.0](#)


## v1.1.0
> Release date: February 17th, 2022

### ***Features***

- Excel template download filled with current assesment’s data
- Import Excel template and display new content/values
- Improved error display for validations and processing
  -  A new section will appear detailing the errors that caused the "Process ended with errors message"
- Added a validation in both the Excel Template and the Config App for the Form Names length (Minimum of 2 and Maximum of 220 charaters).
- Added a [C] to the end of the Form Names when a question is critical, this is used to identify which questions are configured as such when the users are working with the checklists.

### ***Bug Fixes***
- N/A

### ***Download***
[Program Config App v1.1.0](#)



## v1.0.0
> Release date  *January 12th, 2022* 

### ***Features***
- Home screen as a Program listing (HNQIS Programs only) 
- Program Stage Listing for selected program 
- Section/Data Elements listing for Assessment Stage
- Drag and Drop Functionality
  - Reordering sections
  - Reordering data elements within the same section
  - Drag and drop data element between sections
- Validations applied
  - On Excel file while editing
  - Web Validations when saving changes
- Persist changes after reordering sections/data elements (save to dhis2 instance)
- Program Rules building automation (program rules related to scoring processes on HNQIS2 Programs)

### ***Bug Fixes***
- N/A

### ***Download***
[Program Config App v1.0.0](#)

