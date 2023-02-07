NOTE: This page covers all bug fixes and enhancements enacted by MCSP-16 Team 2
***


## General
* Teamwork assessment and tech assessment removed from grading average
* Improved render speed of graph by having math calculated through SQL functions
* Replaced Asana authorization with JSON Web Tokens


## Login 


## Instructor 
* Refactored graph modal to only assess cohort averages for 9 graded assessments
* Refactored studentList modal to display student's overall learn assessment average
* Refactored student table in database.sql to have a column for 9 assessment grades
* Refactored studentInfo modal - was displaying all student project grades in an individual's student info - now the modal only displays that selected student's project grade
* Added feature that enables teacher to change names of students
