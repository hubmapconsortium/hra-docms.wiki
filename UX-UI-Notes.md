## UX Functionality Notes

### Date Format
* Dates are written in the international format: YYYY-MM-DD

### Create Account/Log In
* Users create accounts/log in using their ORCID credentials
* Editors are identified by their ORCID credentials

### Help Pattern
* The system needs to autofill the email of the user when the modal opens

### Auto-Save Digital Object Submission/Review
* The system should auto-save an Author’s digital objects during submission
* The system should auto-save a review for the Reviewer
* The system will provide a notification for incomplete author or reviewer submissions

### Lead Author ASCT+B Table
* Selecting a provided organ vs suggesting a new organ:
* Should the user select an organ from the radio button list, the system will provide the link to the GID
* Should the user select the “Suggest a new organ” radio button input form, the system will recommend either uploading a CSV or inputting a URL
* The system will generate a .csv file to store in the database for all URLs provided by ASCT+B authors
* This needs to happen for versioning

### Load Profile in New Tab
* Should any persona click on another user’s linked name, the system should always open the profile in a new tab

### Lists - Expertise, Organs, Consortia
* Lists have an other option with a form field, allowing the user to suggest a new organ, expertise, or consortium
* Suggestions are managed by the Editor persona
* Create Account and Settings lists have checkbox selections, allowing for multiple selections
* Organ lists while submitting a digital object have radio buttons allowing for one selection


## UI Appearance

### Form Fields
* Outline form field is used most around DO-CMS 
* See Form field | Angular Material	

### Support Changing Themes
* Support for theming changes needs to be built into the system
