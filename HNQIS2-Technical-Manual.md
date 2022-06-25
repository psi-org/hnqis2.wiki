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
        <td>-</td>
    </tr>
    <tr>
        <td>FeedbackText *</td>
        <td>-</td>
    </tr>
    <tr>
        <td rowspan="6">Data Elements</td>
        <td>HNQIS2 - Competency Class *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS2 - Critical Steps *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS2 - Non-critical Steps *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS2 -AP-Action *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS2 -AP-DUE_DATE *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS2 -AP-RESPONSIBLE *</td>
        <td>-</td>
    </tr>
    <tr>
        <td rowspan="5">Tracked Entity Attributes</td>
        <td>HNQIS - Health Area *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Global Score *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Organization Unit *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Assessment Date *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Competency Class *</td>
        <td>-</td>
    </tr>
    <tr>
        <td rowspan="1">Tracked Entity Types</td>
        <td>Assessment HNQIS *</td>
        <td>-</td>
    </tr>
    <tr>
        <td rowspan="2">User Groups</td>
        <td>HNQIS2 - Admins</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS2 - Users</td>
        <td>-</td>
    </tr>
    <tr>
        <td rowspan="2">Legend Sets</td>
        <td>HNQIS - YesNo *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - YesPartialNo</td>
        <td>-</td>
    </tr>
</table>

> **NOTE:** Some components are part of the minimum required Metadata Package, those are highlighted by an asterisk (*).

## Setup using the Program Config App

# Configuration Process

## HNQIS Elements

## Step by step guide

# Set Up Button Metadata Generation

# Local Analytics (Jonathan)


# FAQ


