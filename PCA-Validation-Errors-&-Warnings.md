## Excel Validation
<table>
    <tr>
        <th>Sheet</th>
        <th>Type</th>
        <th>Column / Cell</th>
        <th>Description</th>
        <th>Message</th>
    </tr>
    <tr>
        <td rowspan="5">Instruction</td>
        <td>Conditional Formatting</td>
        <td>C12</td>
        <td>Program name not found or is empty</td>
        <td></td>
    </tr>
    <tr>
        <td rowspan="4">Data Validation</td>
        <td>C12</td>
        <td>Length of Program name should not be longer than 225 characters</td>
        <td>Program name exceeds 225 characters</td>
    </tr>
    <tr>
        <td>C15</td>
        <td>Length of data element should not be greater than 25 characters</td>
        <td>Data Element prefix exceeds 25 characters</td>
    </tr>
    <tr>
        <td>C14</td>
        <td>Should be valid option 'Yes' or 'No'</td>
        <td>Please selct the valid option from the list</td>
    </tr>
    <tr>
        <td>C16</td>
        <td>Should be valid Health Area. Please refer to 'Mapping'> 'Health Area' table for valid options.</td>
        <td>Please select the valid option from the list</td>
    </tr>
    <tr>
        <td rowspan="14">Template</td>
        <td rowspan="8">Data Validation</td>
        <td>B</td>
        <td>Should be valid Section Type
            <ul>
                <li>Section</li>
                <li>Label</li>
                <li>Question</li>
                <li>Score</li>
            </ul>
        </td>
        <td>Please select the valid value from the dropdown</td>
    </tr>
    <tr>
        <td>D</td>
        <td>Should be valid option 'Yes' or 'No'</td>
        <td></td>
    </tr>
    <tr>
        <td>E</td>
        <td>Should be a valid option 'Yes' or 'No'</td>
        <td></td>
    </tr>
    <tr>
        <td>F</td>
        <td>Should be valid value type
            <ul>
                <li>NUMBER</li>
                <li>INTEGER</li>
                <li>INTEGER_POSITIVE</li>
                <li>INTEGER_ZERO_OR_POSITIVE</li>
                <li>TEXT</li>
                <li>LONG_TEXT</li>
                <li>PERCENTAGE</li>
                <li>DATE</li>
                <li>TIME</li>
            </ul>
        </td>
        <td></td>
    </tr>
    <tr>
        <td>G</td>
        <td>Should be a valid option set. Please refer to 'Mapping' > 'Option Sets' table for valid option.</td>
        <td></td>
    </tr>
    <tr>
        <td>H</td>
        <td>Should be a valid Legend set. Please refer to 'Mapping' > 'Legend set' table for valid legend.</td>
        <td></td>
    </tr>
    <tr>
        <td>I</td>
        <td>Should be a valid numeric value</td>
        <td>Value is not numeric</td>
    </tr>
    <tr>
        <td>I</td>
        <td>Value should be greater than '0'</td>
        <td>The numerator for the specified question have to be greater than zero.</td>
    </tr>
    <tr>
        <td rowspan="6">Conditional Formatting</td>
        <td>A</td>
        <td>If 'Structure' has value as 'question' or 'label' corresponding Parent Name 'A' cannot be blank</td>
        <td>A parent name was not defined for the specified element</td>
    </tr>
    <tr>
        <td>C</td>
        <td>If 'Structure' has value then corresponding 'Form Name' cannot be empty.</td>
        <td>A form name was not defined for the specified element.</td>
    </tr>
    <tr>
        <td>C</td>
        <td>Length of the 'Form Name' should be between 2 and 200</td>
        <td>Given form name length is out of the accepted range (Between 2 and 200 characters).</td>
    </tr>
    <tr>
        <td>F</td>
        <td>If 'Structure' has value 'Score' or 'Label' then the valid type is disabled</td>
        <td></td>
    </tr>
    <tr>
        <td>I or J</td>
        <td>If 'Score Numerator' has value then corresponding 'Score Denominator' cannot be empty or vice versa</td>
        <td></td>
    </tr>
    <tr>
        <td>L or M</td>
        <td>If 'Parent Question' exist then corresponding 'Answer Value' should exist or vice versa.</td>
        <td></td>
    </tr>
</table>
