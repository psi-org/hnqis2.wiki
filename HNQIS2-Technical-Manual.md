# <a name="Top"> Table of content </a>

* [ About ](#About) 
* [ HNQIS 2.0 Setup ](#H2Setup)
  * [ Metadata Requirements ](#MetadataReq) 
    * [ Package Components ](#PackageComponents) 
  * [ Set up HNQIS 2.0 using the Program Config App ](#SetUpH2PCA)
    * [ Setup Process ](#SetupProcess)
* [ Scoring in HNQIS 2.0 ](#H2Scoring)
  * [ Calculating a Score Containing Only Questions ](#H2ScoringCalc1) 
  * [ Calculating a Score Containing Multiple Sub-scores ](#H2ScoringCalc2) 
  * [ Calculating the Assessment Score ](#H2ScoringCalc3)
    * [ Calculating the Critical and Non-critical Scores ](#H2ScoringCalc3-1)
  * [ Scoring Limitations ](#H2ScoringCalc4)
    * [ Combining Scores and Questions ](#H2ScoringCalc4-1)
    * [ Leaving Gaps in the Feedback Order ](#H2ScoringCalc4-2)
* [ Competency Classes in HNQIS 2.0 ](#H2Competency) 
* [ Set Up Button Metadata Generation ](#SetUpBtnMetadataGen)
  * [ Scores Check ](#SetupCheckingScores)
  * [ Assessment Questions Check ](#SetupReadingQuestions)
  * [ New Metadata Construction ](#SetupBuildingMeta)
  * [ Old Metadata Deletion ](#SetupDeletingOldMeta)
  * [ New Metadata Import ](#SetupImportingNewMeta)
* [ Local Analytics ](#LocalAnalytics)
* [ FAQ ](#FAQ) 

# <a name="About"> About </a>

This manual details the way that DHIS2 tracker features are used to implement the various concepts in HNQIS. It covers the standardized metadata (Options sets, Data ELements, Tracker Attribute and System Attributes) that the data models uses, as well as how scores and other classifications are calculated. This documentation is directed to administrators that provide support or participate in the checklists configuration process, and are looking to understand the background processes that make HNQIS 2.0 work.

The Program Config App (PCA) allows for an easy and simple way of managing HNQIS Checklist. Currently the PCA is able to install the Metadata required in the DHIS2 server instance, as well as validate and generate HNQIS 2.0 specific metadata.

[Go to the top](#Top)
# <a name="H2Setup"> HNQIS 2.0 Setup </a>

## <a name="MetadataReq"> Metadata Requirements </a>
HNQIS 2.0 requires varios standardized DHIS2 options, data elements, attributes and other objects so a HNQIS checklist can be run on a given DHIS2 instance. The required metadata is either included on a HNQIS 2 export created on another server, or installed by the PCA (Program Configuration APP) - the dedicated DHIS2 web-app that allow you to configure HNQIS checklist. The Program Config App will enable H2 functionality only if the necessary Metadata required has been installed in the server. The necessary metadata package can installed from the PCA itself - see how to install it here.

>**IMPORTANT:** If one or more components of the minimum required Metadata Package are missing from the server, some HNQIS 2.0 features will be automatically disabled until the files are installed/restored.

### <a name="PackageComponents"> Package Components </a>
The PCA includes a Metadata Package with the minimum required Metadata, as well as some other components that are required while creating HNQIS checklists. Each component of the Metadata Package is detailed below:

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

[Go to the top](#Top)

## <a name="SetUpH2PCA"> Set up HNQIS 2.0 using the Program Config App </a>
To ensure the integrity of the HNQIS Metadata Package in the DHIS2 server, the PCA includes a Metadata Checker that also allows for quick repairs in case the Metadata is somehow damaged or lost.

This install/repair option basically performs an import with *Replace strategy* of all the metadata described in the [previous section](#PackageComponents). 

### <a name="SetupProcess"> Setup Process </a>

To set up HNQIS 2.0 while using the PCA first you have to load the app in the Programs Listing and then open the *Settings Menu*.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-main-settings.png">
<p style="margin-bottom: 1em;" align="center"><em>Settings Menu visible from the Programs Listing in the PCA.</em></p>

To access the *Metadata Checker* click on the *HNQIS 2.0 Status* option. This will open a pop-up window detailing the current status of the HNQIS 2.0 Metadata Package in the server.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-hnqis2-status-not-found.png">
<p style="margin-bottom: 1em;" align="center"><em>HNQIS 2.0 status window displaying that the Metadata Package is not installed.</em></p>

In this case, the Metadata Package is not available in the server so it must be installed by clicking the **Install Metadata** button. Doing so will start the installation process which, once completed, will change the information displayed in the window.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-hnqis2-status-installed.png">
<p style="margin-bottom: 1em;" align="center"><em>HNQIS 2.0 Metadata Package successful installation.</em></p>

Naturally, this requires some degree of permissions due to the interaction with various Metadata Objects. The required authorities for this action would be the following:
- Option Sets Add/Update Public
- Attributes Add/Update Public
- Data Elements Add/Update Public
- User Groups Add/Update Public
- Legend Sets Add/Update Public
- Tracked Entity Add/Update Public
- Tracked Entity Attribute Add/Update Public

Lacking any of those authorities will prevent the installation process from completing and will display errors according to the user's permissions.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-hnqis2-status-auth-error.png">
<p style="margin-bottom: 1em;" align="center"><em>Errors displayed when installing the HNQIS 2.0 Metadata with a user that lacks the required authorities.</em></p>

If the HNQIS 2.0 Metadata Package has been installed but somehow any of its contents are lost or damaged, a message will be displayed indicating that the Metadata is incomplete. 

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-hnqis2-status-package-incomplete.png">
<p style="margin-bottom: 1em;" align="center"><em>Error displayed when the Minimum Metadata Package is incomplete or damaged.</em></p>

This will also disable the option to create HNQIS 2.0 Programs from the **Add Program** button and also will prevent access to any HNQIS 2.0 Programs in the server.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-create-program-package-incomplete.png">
<p style="margin-bottom: 1em;" align="center"><em>New HNQIS 2.0 Program option disabled due to the incomplete Minimum Metadata Package.</em></p>

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-overview-open-program-package-incomplete.png">
<p style="margin-bottom: 1em;" align="center"><em>Message displayed when accessing a HNQIS 2.0 Program while the Minimum Metadata Package is incomplete or out of date.</em></p>

This error can be fixed by reinstalling the Metadata Package using the **Install Metadata** button in the HNQIS 2.0 Status window.

[Go to the top](#Top)

# <a name="H2Scoring"> Scoring in HNQIS 2.0 </a>

Assessment scores in HNQIS are calculated using a weighted arithmetic mean of all the answered questions grouped by Compositive Indicators (Also referred as Feedback Orders). The basic formula for the score in a section is the following:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-base.png">

The formula is applied for every score and its nested sub-scores. To explain this further let's create the structure of an example HNQIS 2.0 Checklist.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-hnqis2-technical-scoring-structure.png">
<p style="margin-bottom: 1em;" align="center"><em>Example HNQIS 2.0 Checklist with multiple nested scores. Q means Question.</em></p>

In HNQIS 2.0 you're able to nest scores inside other scores and even combine those nested scores, let's proceed to explain how every score is calculated. You can see that the scoring follows a hierarchy based on how the Assessment is structured, the most important part here is that scores formulas are defined from the lowest level of the hierarchy to the top (from the innermost part of the **Assessment Tree** to the exterior).

> **Assessment Tree:** Name of the structure of the Assessment, it's called  *Tree* because the branching structure resembles a tree.

This means that, in the given example, the first score formulas that will be defined are Score 1.1, Score 1.2, Score 2.1 and Score 3. Also, every score is split in two parts: Numerator and Denominator. This is due to the following reason.

You may think that Score 1 is calculated by performing an average of Sccore 1.1 and Score 1.2, but that's not the case. All of the scores are only defined by the questions contained in each score. So, in this case, the value of Score 1 is determined solely by applying the *Scoring Formula* to questions Q1, Q2, Q3, Q4, Q5, Q6 and Q7; ignoring the independent values of Score 1.1 and Score 1.2.

This is the reason why every score is split between Numerator and Denominator, so that those values can be re-used in the Scoring Formulas of the upper scores.

[Go to the top](#Top)

## <a name="H2ScoringCalc1"> Calculating a Score Containing Only Questions </a>

Let's use the Scoring Formula to define the values of Score 1.1 and Score 1.2, which contain only questions:

>**NOTE:** To simplify this example, every question will have a Numerator and Denominator value of 2.

Splitting the main Scoring Formula in the Numerator and Denominator formulas results in the following set of formulas:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-split.png">

>#### <a name="H2ScoringNumDen"> About the Numerator and Denominator </a>
>
>In reality, both the Numerator and Denominator are also split in two parts: Critical and Non-critical. The sum of Critical Numerator and Non-critical Numerator equals the Numerator of the score, the same applies for the Denominator of the score. This separation of Critical and Non-critical is mainly used for the Assessment Score and the Competency Class calculations, every other score uses the combination of Critical and Non-critical questions. 
>
><img style="margin: 1em 0;" src="./media/pca-eq-scoring-num-den.png">
>
>The use of this distinction will be further explained in the [Calculating the Critical and Non-critical Scores](#H2ScoringCalc3-1) section.
>
>**In this example we will assume that every question is Critical**.

Now, the Score 1.1 which contains questions Q1, Q2 and Q3 would have the following set of formulas:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section1-1.png">

For Score 1.2 containing questions Q4, Q5, Q6 and Q7 the set of formulas would be the following:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section1-2.png">

The same process would be repeated for Score 2.1 and Score 3, that also only contains questions.

[Go to the top](#Top)

## <a name="H2ScoringCalc2"> Calculating a Score Containing Multiple Sub-scores </a>

In order to define the value of Score 1, which contains multiple sub-scores, the Numerators and Denominators of each sub-score are used instead of calculating the average of each section:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section1.png">

This means that, if a score contains more than two sub-scores, the formula would make use of the sub-scores Numerators and Denominators like this:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section-containing-sections.png">

This formula applies even if a sub-score contains more sub-scores, there are no limits for the amount of nested scores.

[Go to the top](#Top)

## <a name="H2ScoringCalc3"> Calculating the Assessment Score </a>

>**IMPORTANT:** The Assessment Score (also referred to as Global Score) is determined by the score of the Critical Questions in the checklist. If a HNQIS 2.0 Checklist doesn't contain Critical Questions, the score will be determined by the Non-critical Questions.

After all the main scores are defined (Score 1, Score 2 and Score 3 for this example), now is time to define the Assessment Score Formula, which basically is calculated in the same way as a Score containing multiple sub-scores.

The only important consideration is that this formula only includes Critical Questions (while the other ones included both Critical and Non-critical questions). Remember that if a checklist contains only Non-critical Questions, the Assessment Score will be based on those questions instead of the Critical Questions.

The Numerators and Denominators for each score in the example are the following:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-all-sections.png">

Now, using the formula defined in the [ previous section ](#H2ScoringCalc2) the Assessment Score of this example ends up being:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-assessment.png">

The formula for the Assessment Score in this example ended up including all the questions in the checklist due to the assumption made at the beginning of this section. Imagine for a moment that the only Critical Questions in the checklist were Q1, Q2, Q3, Q8 and Q9; in that case the Assessment Score formula would be the following:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-assessment-variation.png">

The PCA will automatically manage all the Critical and Non-critical Questions, so you don't have to worry about dealing with those tedious calculations. By the way, this is how the last equation looks like for DHIS2:

```
((((#{_S1Q1}*2+#{_S1Q2}*2+#{_S1Q3}*2)+(#{_S3Q1}*2+#{_S3Q2}*2)))) / 
(((d2:countIfZeroPos('_S1Q1')*2+d2:countIfZeroPos('_S1Q2')*2+d2:countIfZeroPos('_S1Q3')*2)+(d2:countIfZeroPos('_S3Q1')*2+d2:countIfZeroPos('_S3Q2')*2)))
```

You're welcome!

[Go to the top](#Top)

### <a name="H2ScoringCalc3-1"> Calculating the Critical and Non-critical Scores </a>

Previously, a special condition was presented to demonstrate the Assessment Score calculation. This condition was to assume that every question in the assessment was Critical, but in most cases, HNQIS Checklists contain a combination of Critical and Non-critical questions.

The Assessment Score will always be defined by the **Critical Score**, unless there are no Critical Questions in the Assessment. In the case that there are no Critical Questions, the Assesment Score will be defined by the **Non-critical Score**. Even if the Non-critical score is not always needed for the Assessment Score calculation, it's still used for the [Competency Class Calculation](#H2Competency).

Now, to define both formulas, the formula for [Scores with multiple sub-scores](#H2ScoringCalc2) is used as the base:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section-containing-sections.png">

Then, taking into account that both the Numerator and Denominator can be split into Critical and Non-critical as briefly described [previously](#H2ScoringNumDen), the **Critical Score** and **Non-critical Score** are defined as follows:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section-crit-noncrit.png">

In the the [Calculating the Assessment Score](#H2ScoringCalc3) section, a new example was proposed were questions Q1, Q2, Q3, Q8 and Q9 were Critical and the others were Non-critical. This would result in the following Critical and Non-critical scores:

<img style="margin: 1em 0;" src="./media/pca-eq-scoring-section-crit-noncrit-example.png">

This surely is confusing, but don't worry, the PCA got you covered! Just keep in mind that all the other scores don't make a distinction between Critical and Non-critical questions, this is only used for the Assessment Score and the Competency Classification.

>**PRO TIP:** The key to understand how these calculations work is to notice that all the formulas are basically the same. If a question is Critical, it'll be grouped with the Critical Numerators and Denominators, and if a question is Non-critical, it'll be grouped with the Non-critical Numerators and Denominators. Everything else is still the same.

[Go to the top](#Top)

## <a name="H2ScoringCalc4"> Scoring Limitations </a>

As powerful as the scoring generation may seem, there are some important limitations to consider.

### <a name="H2ScoringCalc4-1"> Combining Scores and Questions </a>

Scores and questions cannot be grouped together. This means that if a score contains a sub-score, it cannot contain questions like this:

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-hnqis2-technical-scoring-structure-error.png">
<p style="margin-bottom: 1em;" align="center"><em>A new score added that contains a sub-score and more questions.</em></p>

This cannot be handled by the PCA as of v1.4.0, and will prevent the **Set Up Program** functionality from completing the process. To fix the issue in this example, questions Q15, Q16 and Q17 must be stored in another score like this:

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-hnqis2-technical-scoring-structure-error-fix.png">
<p style="margin-bottom: 1em;" align="center"><em>Adding Score 4.2 to contain questions Q15, Q16 and Q17 would fix the issue.</em></p>

[Go to the top](#Top)

### <a name="H2ScoringCalc4-2"> Leaving Gaps in the Feedback Order </a>

Another important limitation is the consistency while using Feedback Orders. Feedback Order gaps are not allowed as those may present issues while using the Feedback Module in the Android App, so the PCA validates the Feedback Order of each question to ensure that those are continuous while also presenting recommended fixes.

>**NOTE:** Remember that Feedback Order is the same as Compositive Indicator.

In the current example, defining the Score 6 would create a Feedback Order gap as all the scores would follow the sequence [ 1, 1.1, 1.2, 2, 2.1, 3, 4, 4.1, 4.2, **6** ], where the Score 5 is missing. 

Many other scores can generate gaps, but you may be asking why isn't the jump from score 1.2 to 2 considered as a gap. Gaps at the end of a sub-sequence don't affect the Android App, but adding a score like 1.4 would generate a gap in the sub-sequence [ 1.1, 1.2, **1.4** ] as the Score 1.3 would be missing.

>**NOTE:** Nested scores are considered sub-sequences, in this example the nested scores 1.1 and 1.2 are a sub-sequence of Score 1.

Below you'll find a table with many examples of correct and incorrect Feedback Order sequences, that may help clarify this concept.

<table style="width: 100%">
    <tr>
        <th>Example</th>
        <th>Validity</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <li>2</li>
                <li>3</li>
                <li>4</li>
                <li>5</li>
            </ul>
        </td>
        <td align="center">✅</td>
        <td>Integer sequences are valid.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <li>3</li>
                <li>4</li>
                <li>5</li>
            </ul>
        </td>
        <td align="center">❌</td>
        <td>The Score 2 has been skipped, generating a gap.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <li>2</li>
                <li>2</li>
                <li>2</li>
                <li>3</li>
                <li>4</li>
            </ul>
        </td>
        <td align="center">❌</td>
        <td>Scores cannot be duplicated, in this case Score 2 is repeated several times.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <li>1.2</li>
                    <li>1.3</li>
                    <li>1.4</li>
                </ul>
                <li>2</li>
                <li>3</li>
                <li>4</li>
                <li>5</li>
                <ul>
                    <li>5.1</li>
                    <li>5.2</li>
                    <li>5.3</li>
                </ul>
            </ul>
        </td>
        <td align="center">✅</td>
        <td>Combining integer sequences with sub-sequences is valid.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <li>1.2</li>
                    <li>1.3</li>
                    <li>1.4</li>
                    <li>1.9</li>
                </ul>
                <li>2</li>
                <li>3</li>
            </ul>
        </td>
        <td align="center">❌</td>
        <td>Scores 1.5, 1.6, 1.7 and 1.8 have been skipped, generating a gap.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <ul>
                        <li>1.1.1</li>
                        <ul>
                            <li>1.1.1.1</li>
                            <li>1.1.1.2</li>
                        </ul>
                        <li>1.1.2</li>
                        <ul>
                            <li>1.1.2.1</li>
                            <li>1.1.2.2</li>
                        </ul>
                    </ul>
                    <li>1.2</li>
                    <li>1.3</li>
                    <li>1.4</li>
                </ul>
            </ul>
        </td>
        <td align="center">✅</td>
        <td>Sub-sequences inside sub-sequences are valid.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <ul>
                        <li>1.1.1</li>
                        <ul>
                            <li>1.1.1.2</li>
                            <li>1.1.1.3</li>
                        </ul>
                    </ul>
                    <li>1.2</li>
                    <li>1.3</li>
                    <li>1.4</li>
                </ul>
            </ul>
        </td>
        <td align="center">❌</td>
        <td>Score 1.1.1.1 has been skipped, generating a gap.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <ul>
                        <li>1.1.1.1</li>
                        <li>1.1.1.2</li>
                        <li>1.1.2</li>
                        <ul>
                            <li>1.1.2.1</li>
                            <li>1.1.2.2</li>
                        </ul>
                    </ul>
                    <li>1.2</li>
                    <li>1.3</li>
                    <li>1.4</li>
                </ul>
            </ul>
        </td>
        <td align="center">❌</td>
        <td>Skipping a level in a sub-sequence is invalid. The Score 1.1.1 is missing.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <ul>
                        <li>1.1.1</li>
                        <ul>
                            <li>1.1.1.1</li>
                            <ul>
                                <li>1.1.1.1.1</li>
                                <ul>
                                    <li>1.1.1.1.1.1</li>
                                    <li>...</li>
                                </ul>
                            </ul>
                        </ul>
                    </ul>
                </ul>
            </ul>
        </td>
        <td align="center">✅</td>
        <td>There's no limit in the amount of nested sub-sequences. Just ensure that there are no gaps present.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <ul>
                    <li>1.1</li>
                    <li>1.2</li>
                </ul>
                <li>2</li>
                    <ul>
                        <li>2.1</li>
                        <li>2.2</li>
                        <li>1.3</li>
                        <li>1.4</li>
                    </ul>
                <li>3</li>
                    <ul>
                        <li>1.5</li>
                        <li>3.1</li>
                    </ul>
            </ul>
        </td>
        <td align="center">✅</td>
        <td>Scores can be mixed with other scores. Just ensure that there are no gaps present.</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>1</li>
                <li>4</li>
                <li>2</li>
                <li>5</li>
                <li>3</li>
            </ul>
        </td>
        <td align="center">✅</td>
        <td>Scores are not bound to follow a specific order, those can be defined in any order. Just ensure that there are no gaps present. This also extends to sub-scores.</td>
    </tr>
</table>

[Go to the top](#Top)





Why as DEs with assign rule, instead of Prg Indicators

Scoring logic PR

WIP











[Go to the top](#Top)

# <a name="H2Competency"> Competency Classes in HNQIS 2.0 </a>
Competency conditions
Competency logic PR
WIP

[Go to the top](#Top)





















# <a name="SetUpBtnMetadataGen"> Set Up Button Metadata Generation </a>

After a HNQIS 2.0 Program has been Validated and Saved, the **Set Up Program** button is enabled. This button creates all the necessary Program Rules for the Program to behave as an Assessment tool, this includes the Scores Calculations, Parent-Child Questions logic and more.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-hnqis2-programs-save-completed.png">
<p style="margin-bottom: 1em;" align="center"><em>Message displayed after saving changes in a HNQIS 2.0 Program.</em></p>

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-hnqis2-programs-set-up-button-enabled.png">
<p style="margin-bottom: 1em;" align="center"><em>Set up Program button enabled.</em></p>

Clicking this button starts the Metadata Building process that consists of five main steps:

1. Checking Scores
2. Reading assesment's questions
3. Building new metadata
4. Deleting old metadata
5. Importing new metadata

A window appears detailing the progress in the setup process in the form of a checklist of tasks.

<img style="margin-top: 1em; min-width: 100%;" src="./media/pca-hnqis2-programs-set-up-button-progress.png">
<p style="margin-bottom: 1em;" align="center"><em>Setup task progress checklist displayed in a pop-up window.</em></p>

Each step will be detailed in the following sections.
## <a name="SetupCheckingScores"> Scores Check </a>
WIP

[Go to the top](#Top)










## <a name="SetupReadingQuestions"> Assessment Questions Check </a>
WIP

[Go to the top](#Top)

















## <a name="SetupBuildingMeta"> New Metadata Construction </a>
WIP

[Go to the top](#Top)















## <a name="SetupDeletingOldMeta"> Old Metadata Deletion </a>
WIP

[Go to the top](#Top)














## <a name="SetupImportingNewMeta"> New Metadata Import </a>
WIP

[Go to the top](#Top)














# <a name="LocalAnalytics"> Local Analytics </a>
WIP

[Go to the top](#Top)
















# <a name="FAQ"> FAQ </a>
WIP

