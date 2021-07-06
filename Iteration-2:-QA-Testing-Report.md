# Testing Scope
Testing for the iteration 2 deliverable was a more comprehensive end to end testing process. The core game system and the administrative workflows have been completed, so the scope of testing needed to be more in depth. Manual testing included looking for bugs, logical errors or erroneous behavior. Additional unit tests were added to cover any newly added models or controller/DAL functionality. Any bugs or deficiencies found during the testing process have been documented below and will be added as Issues for remediation during Iteration 3. 

## Automated Testing
The core suite of unit tests did not receive too many new additions in Iteration 2. Several new models were added, and new controller/DAL functions related to the newly added Stored Procedures were added to the test suite. One Iteration 1 test for the User class needed to be edited to account for a change in the models data types, and one unit test that previously tested writing to the User DB table was removed due to new constraints being placed on this table, preventing hard coded dummy data from being written in. 

## Manual/Usability Testing
The majority of Iteration 2 testing was done as manual testing. The main focus during this sprint was testing the main gameplay loop of creating a customized game, playing through the game, verifying answer/score, and being able to start a new game or logout once the quiz has concluded. On the Admin side, the majority of functionality has been implemented, so testing needed to verify that at all times, appropriate and accurate data is being pulled in and populated to each module, and any methods of updating, adding or deleting functions correctly and does not negatively affect the users current game session.

# Known Issues/Bugs
There are currently no known bugs at this time
