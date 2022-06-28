# Table of content 

# HNQIS 2.0 Setup

The Program Config App (PCA) allows for an easy and simple way of managing HNQIS Checklist. Currently the PCA is able to install the Metadata required in the DHIS2 server instance, as well as validate and generate HNQIS 2.0 specific metadata.

This manual details the technical aspects of the HNQIS 2.0 features of the PCA, as well as some background processes that allow the generation of metadata based on the users configurations. This documentation is directed to those users that provide support or participate in the checklists configurations.

## Metadata Requirements
The HNQIS 2.0 features of the Program Config App are enabled only if the necessary Metadata Packages has been installed in the server. This package is included as part of the source code of the PCA and the app itself includes an *Install* feature that will also be explained.

>**IMPORTANT:** If one or more components of the minimum required Metadata Package are missing from the server, some HNQIS 2.0 features will be automatically disabled until the files are installed/restored.

### Package Components
The PCA includes a Metadata Package with the minimum required Metadata, as well as some other components that are useful while creating HNQIS checklists. Each component of the Metadata Package is detailed below:

<table style="width: 100%">
    <tr>
        <th>Component Type</th>
        <th>Component Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td rowspan="6">Option Sets</td>
        <td>HNQIS Health Areas *</td>
        <td>The list of Health Areas available. Health Areas are used to group HNQIS checklist into categories.</td>
    </tr>
    <tr>
        <td>HNQIS Competency *</td>
        <td>The three Competency Classes used in most HNQIS checklists. The available options are: <em>Competent</em>, <em>Competent but needs improvement</em> and <em>Not Competent</em>.
        </td>
    </tr>
    <tr>
        <td>HNQIS - Yes1No0</td>
        <td>Basic Option Set used for questions during an assesment where Yes is the correct answer and No is the incorrect one. The available options are: <em>Yes</em> and <em>No</em>.</td>
    </tr>
    <tr>
        <td>HNQIS - Yes0No1</td>
        <td>Basic Option Set used for questions during an assesment, it is the opposite of the <strong>HNQIS - Yes1No0</strong> Option Set. The available options are: <em>Yes</em> and <em>No</em>.</td>
    </tr>
    <tr>
        <td>HNQIS - Yes1Partial0.5No0</td>
        <td>Basic Option Set used for questions during an assesment, almost the same as the <strong>HNQIS - Yes1No0</strong> Option Set but adding an intermediate answer. The available options are: <em>Yes</em>, <em>Partial</em> and <em>No</em>.</td>
    </tr>
    <tr>
        <td>HNQIS - RealSimulated</td>
        <td>Basic Option Set used for questions during an assesment. The available options are: <em>Real</em> and <em>Simulated</em>.</td>
    </tr>
    <tr>
        <td rowspan="2">Attributes</td>
        <td>FeedbackOrder *</td>
        <td>Attribute used to store the Feedback Order (previously known as Compositive Indicator in HNQIS 1.X) of a HNQIS Data Element.</td>
    </tr>
    <tr>
        <td>FeedbackText *</td>
        <td>Attribute used to store the Feedback Text (displayed in the Feedback Module in the Android App) of a HNQIS Question or Label Data Element.</td>
    </tr>
    <tr>
        <td rowspan="6">Data Elements</td>
        <td>HNQIS2 - Competency Class *</td>
        <td>Data Element used to store the Competency Class value defined by the Competency Calculations Program Rules of each HNQIS 2.0 Program.</td>
    </tr>
    <tr>
        <td>HNQIS2 - Critical Steps *</td>
        <td>Data Element used to store the Critical Questions Score value defined by the <strong>Calculated - Critical Questions</strong>  Program Rule of each HNQIS 2.0 Program.</td>
    </tr>
    <tr>
        <td>HNQIS2 - Non-critical Steps *</td>
        <td>Data Element used to store the Non-Critical Questions Score value defined by the <strong>Calculated - Non-Critical Questions</strong> Program Rule of each HNQIS 2.0 Program.</td>
    </tr>
    <tr>
        <td>HNQIS2 -AP-Action *</td>
        <td>Data Element used to store the Agreed Actions from the Action Plan Stages of HNQIS 2.0 Programs.</td>
    </tr>
    <tr>
        <td>HNQIS2 -AP-DUE_DATE *</td>
        <td>Data Element used to store the Due Date of the Agreed Actions from the Action Plan Stages of HNQIS 2.0 Programs.</td>
    </tr>
    <tr>
        <td>HNQIS2 -AP-RESPONSIBLE *</td>
        <td>Data Element used to store the person Responsible of the Agreed Actions from the Action Plan Stages of HNQIS 2.0 Programs.</td>
    </tr>
    <tr>
        <td rowspan="5">Tracked Entity Attributes</td>
        <td>HNQIS - Health Area *</td>
        <td>Attribute used to store the Health Area corresponding to a particular HNQIS Program. The value is automatically set by the <strong>Attributes - Assign Health Area</strong> Program Rule of each HNQIS 2.0 Program.</td>
    </tr>
    <tr>
        <td>HNQIS - Global Score *</td>
        <td>Attribute used to store the Assessment Score corresponding to a particular HNQIS Program. The value is automatically set by the <strong>Attributes - Assign Global Score</strong> Program Rule of each HNQIS 2.0 Program.</td>
    </tr>
    <tr>
        <td>HNQIS - Organization Unit *</td>
        <td>Attribute used to store the code corresponding to the selected Organisation Unit for the HNQIS Assessment. The value is automatically set by the <strong>Attributes - Assign OU</strong> Program Rule of each HNQIS 2.0 Program. This requires a Organisation Unit to have a Code configured in DHIS2, otherwise the attribute will be left empty.</td>
    </tr>
    <tr>
        <td>HNQIS - Assessment Date *</td>
        <td>Attribute used to store the Enrollment Date (which represents the Assessment Date) of the HNQIS Assessment. The value is automatically set by the <strong>Attributes - Assign Enrollment Date</strong> Program Rule of each HNQIS 2.0 Program.</td>
    </tr>
    <tr>
        <td>HNQIS - Competency Class *</td>
        <td>Attribute used to store the Competency Class of the HNQIS Assessment depending on the Competency Classification conditions based on the Critical and Non-Critical Scores. The value is automatically set by the <strong>Attributes - Assign Competency</strong> Program Rule of each HNQIS 2.0 Program. If the program is configured not to use Competency Class, this attribute is removed. </td>
    </tr>
    <tr>
        <td rowspan="1">Tracked Entity Types</td>
        <td>Assessment HNQIS *</td>
        <td>Used to represent a HNQIS Assessment in the Tracker Program structure of DHIS2. It contains the Tracked Entity Attributes mentioned previously.</td>
    </tr>
    <tr>
        <td rowspan="2">User Groups</td>
        <td>HNQIS2 - Admins</td>
        <td>Sample User group for HNQIS2 administrators (configurators). Usually, Users within this User Group would be able to view/edit Metadata and also capture/view Data.</td>
    </tr>
    <tr>
        <td>HNQIS2 - Users</td>
        <td>Sample User group for HNQIS2 users (supervisors). Usually, Users within this User Group would be able to only view Metadata and also capture/view Data.</td>
    </tr>
    <tr>
        <td rowspan="2">Legend Sets</td>
        <td>HNQIS - YesNo *</td>
        <td>Basic Legend Set that links the values between 0.5 and 10 (correct answer) with the color green and the values lower than 0.5 (incorrect answer) with the color red.</td>
    </tr>
    <tr>
        <td>HNQIS - YesPartialNo</td>
        <td>Variation of the <strong>HNQIS - YesNo</strong> Legend Set that links the values between 0.6 and 10 (correct answer) with the color green, values between 0.4 and 0.6 (partially incorrect answer) with the color orange and the values lower than 0.4 (incorrect answer) with the color red.</td>
    </tr>
</table>

> **NOTE:** 
> - Some components are part of the minimum required Metadata Package, those are highlighted by an asterisk (*).
> - The Program Rules mentioned are generated automatically using the **Set Up Program** button of the PCA when in HNQIS Mode.

## Setup HNQIS 2.0 using the Program Config App

# Configuration Process

## HNQIS Elements

## Step by step guide

# Set Up Button Metadata Generation

# Local Analytics (Jonathan)


# FAQ


