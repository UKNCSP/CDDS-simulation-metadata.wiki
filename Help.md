## Fixing A Mistake On An 'Add/Modify Workflow Metadata' Issue Form

### What to do ...
In the event that you make a mistake when filling out the '"Add/Modify Workflow Metadata' issue form (e.g. an input gets flagged as invalid or you notice a typo in one of your inputs(not including the model workflow ID)) there are 2 potential solutions, the method that you choose is up to your personal preference:

1. Navigate to the issue that was created when you filled out the form. Note that this issue may be marked as 'closed'. At the top of the box containing the issue body select the options button (shown as 3 horizontal dots that will read as "issue body actions" when hovered over). This will allow you to edit the issue body and make any changes that you need. If choosing this option, it is important that the markdown structure of the issue body remains unchanged to avoid parsing errors. Once you have made your changes, ensure that you save them by clicking the save button at the base of the issue body. If you do not hit save, these changes will not be applied.

2. If you are not confident with markdown structure or would prefer a more structured solution, you can simply fill out a new issue form containing the corrected information. This method may be more time consuming as you will be required to re fill out all of the information within the form. However, this option is typically safer if fixing multiple errors or for those who are less confident with markdown syntax.


### What to do if you've entered an incorrect model workflow ID...
If an error is made when entering the model workflow ID, please raise a standard issue (not a new 'Add/Modify Workflow Metadata' form). The issue body should contain the following information:
- The model workflow id of the incorrectly submitted metadata
- The correct model workflow id
- If the submitted metadata configuration file contained any other errors or typos
This issue will then be handled directly by a member of the team who will either advise you on next steps or make the required changes manually.


### What happens once the changes have been made...
After saving your changes or re submitting your form, the workflow which handles your submission will be re triggered and your inputs will be re verified. If any invalid inputs are found you will receive a comment from the github actions bot under the issue related to your submission notifying you of any problems. These can be fixed as described above. If all entries are valid, a pull request will be created so that your changes can be reviewed by a member of the team. It would be valuable to us if a brief comment could be left under this pull request explaining the reason for the change so that full transparency is maintained and changes can be easily traced. Please do not attempt to merge pull requests or delete incorrect metadata files yourself - these actions will be handled by a member of the @UKNCSP/CDDS team.

If you come across any issues that you are unable to resolve or are unsure with how to proceed, please raise an issue or contact a member of the @UKNCSP/CDDS team.

## Fixing An Invalid Entry On An 'Add/Modify Workflow Metadata' Issue Form

Once an issue form is submitted, the field entries go through various checks to ensure that they are valid.
In the event that any invalid entries are found, a comment will be left by the github actions bot under the issue that was created when you filled out your issue form. This comment should provide an error message and briefly explain why it is considered invalid. For more information on how to go about fixing these issues, please see the user documentation: [Fixing A Mistake On An 'Add/Modify Workflow Metadata' Issue Form](https://github.com/UKNCSP/CDDS-simulation-metadata/blob/main/docs/user_documentation/fixing_issue_form_mistakes.md). Please see the table below for a more detailed explanation as to why your entry may have been flagged as invalid.

If you are unable to resolve a validation error and you believe your input to be valid, please raise an issue or contact a member of @UKNCSP/CDDS. Validation criteria may continue to change and become more inclusive of edge cases as they are discovered.

### More information on what different error messages mean...
| Error Message |  Additional Details |
| -------- | -------- |
| "Incompatible calendar: expected 360_day or gregorian" | CDDS currently only accepts 2 types of calendar '360_day' or 'gregorian'. Attempting to input any other calendar type will result in the input being flagged as invalid. These inputs are case and whitespace sensitive, if you have input a valid option but it is still being flagged as invalid, please check that the input has been written exactly as shown: '360_day' or 'gregorian'. Inputs such as '360 day' or 'Gregorian' will result in an error. |
| "Invalid datetime format" | The datetime input is invalid and has triggered an [IsodatetimeError](https://github.com/metomi/isodatetime/blob/master/metomi/isodatetime/exceptions.py) or [ISO8601SyntaxError](https://github.com/metomi/isodatetime/blob/master/metomi/isodatetime/exceptions.py). The script expects a yyyy-mm-ddTHH:MM:SSZ format, but can parse shortened versions (e.g. yyyy or yyyy-mm). Issues commonly arise if the user provides a full datetime string but either misses out or makes a typo concerning the T and Z separators. |
| "Missing field" | This is a general error that arises when a required field has no entry. This could be triggered if a core field is missed or in a case where the mass data class has been set to "ens" but no ensemble member ID has been provided. |
| "Missing required parent field" | This is flagged when core parent branch information is missing. These fields are conditional and are only required for workflows with a standard branch method. If this error is appearing for a "no parent" branching method, please verify that you have selected "no parent" under the branching method field on the form. |
| "Unexpected field" | An unnecessary or contradicting field has been provided. Common are if the branching method has been set to "no parent" but parent information has been provided, or if the mass data class has been set to "crum" but a mass ensemble ID has been provided. |
| "Model workflow ID is incorrectly formatted: expected a-bc123" | The model workflow ID does not follow the expected regular expression (typically of the form a-bc123). In some rare cases, the workflow ID may follow the form mi-ab123. |
| "Variant label is incorrectly formatted: expected r1i1p1f2 like format" | Much like the model workflow ID, this error is raised when the variant label does not follow the expected regular expression. |
| "Atmospheric timestep is invalid" | The atmospheric timestep provided is either a non-integer or an impossible value (e.g. is negative). |
| "End date cannot be earlier than start date" | The input start and end date conflict, implying that simulation is running backwards in time (i.e. the end date comes earlier in time than the start date.) |