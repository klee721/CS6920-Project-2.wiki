# Testing Scope

Testing for the iteration 1 deliverable is limited to the delivered User Stories on the font end and automated testing for the model and controller classes utilized in this version. Front end functionality was manually tested by all members of the team for inconsistent behaviors, logic loopholes and problematic UI elements. Non-critical issues discovered after code freeze on 6/17 have been logged into the Known Issues section of this document for remediation during Iteration 2. 


## Automated Testing

The automated testing suite for this iteration is limited to a model test set for the User and Question classes. Each suite tests each getter and setter for the Model elements. The Controller test suites test the Controller and associated parallel methods in the DAL class for expected DB query results. As of the Iteration 1 submission, all unit testing for the Iteration 1 version are in a passing state. 


## Manual/Usability Testing

A full team regression testing pass was performed on the Iteration 1 submission build. Currently the bulk of functionality is in the login system, UI form navigation, and admin dashboard functionality. These systems were tested by the whole team, looking for issues and incorrect functionality. All collected issues were gathered and reported on 6/19 on the below Known Issues section 


# Known Issues/Bugs
* The User database table does not currently have a unique constraint on **Usernames**. This only exists on the backend and is prevented programmatically in the code. 
* First and Last Name in the DB must not be unique.


