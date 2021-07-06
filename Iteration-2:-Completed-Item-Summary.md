### Database <br>
- Added 80 questions with correct answers to the DB.
- Added additional fields to the DB on demand (e.g., the explanation column to the Questions table).

### Stored Procedures <br>
- Created stored procedures for the User report and application flow.
- Created stored procedures for the Initiating the Quiz.
- Created stored procedures for getting the specific quiz question
- Created stored procedures for updating the user answer for the specific quiz question

### Player User Stories: <br>
1. Generated a custom quiz with selected parameters based on the category, age range, and the number of questions. <br>
2. Structured and ensured a normal game flow so that the user is able to select and submit an answer, to see whether it was correct, to navigate to the next question and complete the game. <br>
3. Created a user report with quiz history. <br>
4.  Added scaffold for functionality to tag questions as "favorites" during Iteration 3

### Administrator User Stories: <br>
1. Admin interface to add, view and update question information. Includes: <br>
- field validation <br>
2. Admin interface to search the question by id or username. Includes: <br>
- field validation <br>

### Addressed Issues
- added a UNIQUE constraint for the username column; removed UNIQUE constraint from the First and Last name; updated UI. <br>
- for the age entry, only numbers are allowed to be entered when typing in the textbox <br>
- password verification when creating the password

### Application <br>
- .exe file <br>

### Tests <br>
- Model and Controller Tests <br>
- Manual Tests <br>
