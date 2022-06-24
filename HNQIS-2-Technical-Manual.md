# Table of content 

# HNQIS 2.0 Setup

The Program Config App (PCA) allows for an easy and simple way of managing HNQIS Checklist. Currently the PCA is able to install the Metadata required in the DHIS2 server instance, as well as validate and generate HNQIS 2.0 specific metadata.

This manual details the technical aspects of the HNQIS 2.0 features of the PCA, as well as some background processes that allow the generation of metadata based on the users configurations. This documentation is directed to those users that provide support or participate in the checklists configurations.

## Metadata Requirements
The HNQIS 2.0 features of the Program Config App are enabled only if the necessary Metadata Packages has been installed in the server. This package is included as part of the source code of the PCA and the app itself includes an *Install* feature that will also be explained.

>**IMPORTANT:** If one or more components of the Minimum Metadata Package are missing from the server, some HNQIS 2.0 features will be automatically disabled until the files are installed/restored.

### Package Components

Each component of the Metadata Pachage is detailed below:

<table style="width: 100%">
    <tr>
        <th style="width: 25%">Component Type</th>
        <th style="width: 30%">Component Name</th>
        <th style="width: 45%">Description</th>
    </tr>
    <tr>
        <td rowspan="6">Option Sets</td>
        <td>HNQIS Health Areas *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS Competency *</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Yes1No0</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Yes0No1</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - Yes1Partial0.5No0</td>
        <td>-</td>
    </tr>
    <tr>
        <td>HNQIS - RealSimulated</td>
        <td>-</td>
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
        <td>Tracked Entity Types</td>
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

> **NOTE:** Some components are part of the Minimum Metadata Package, those are highlighted by a star (*)

## Setup using the Program Config App

# Configuration Process

## HNQIS Elements

## Step by step guide

# Set Up Button Metadata Generation

# Local Analytics (Jonathan)


# FAQ


