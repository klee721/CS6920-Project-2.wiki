### Database <br>

- Added an additional table and fields to the DB on demand (the Favorites table).
- Added active flag to the questions table.

### Stored Procedures <br>
- Created a new stored procedure for the Favorites functionality
- Created new procedure for the User Games Summary
- Modified the existing stored procedure EndQuiz to end quiz with stats
- modified the InsertQuizGameDetails procedure to take only active questions

### Player User Stories: <br>
Player User Stories:
1) As a player, I want to be able to add, remove and review my saved questions for future study
2) As a player, I want to be able to select up to 10 questions for a custom quiz
3) As a player, I want to be able review my end-of-quiz stats and Player Summary Report
4) As a player, I want to be able to review explanations for why an answer is correct/incorrect 

### Administrator User Stories: <br>
1. As an administrator, I want to be sure that password meets the secure password requirements:<br>
- At least one lower case letter<br>
- At least one upper case letter<br>
- At least special character<br>
- At least one number<br>
- At least 8 characters length<br>
2. As an administrator, I want to enable and disable the question content including the answers, categories and age range. Disabled questions don't show up in the game.<br>
3. As an administrator, I want to be able to add and update the question's explanation field. Confirmation message should be displayed.<br>
4. As an administrator, I want to view the User Games Summary Report.<br>

### Addressed Issues
- fixed an issue with the report appearance <br>
- for the age entry, only numbers are allowed to be entered when typing in the textbox <br>
- password verification when creating/updating the password
-  closing the application upon exiting the game, so the app doesn't run in the background

### Design
- Updated the design of the application

### Application <br>
- .exe file <br>

### Tests <br>
- Model and Controller Tests <br>
- Manual Tests <br>


### Known Bugs 
There are no known bugs for existing functionality
