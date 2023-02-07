NOTE: This page covers bug fixes and enhancements recommended by MCSP-16 Team 2
***


## General
* Reduce the amount of modals on the front end 
* Modernize front end


## Login 
* Remove pop up modals or find alternative
* JWT has some security flaws - look for alternative Authorization methods


## Instructor 
* Improve load speed of user profile picture
* UseEffect on studentList Modal is stuck in a loop. Will automatically rerender page whenever updates are made if the useEffect is used, however, repeated network request eventually crash the sight. Temporary solution is to put a setTimeout on the useEffect, but application will not pass soak test if done this way. 
* Feature that provides instructor comments for students