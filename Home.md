****Assignment**** 

For this assignment you must develop a system for registering _students_ and _courses_. The system must contain information about the course, the students, as well as what students are studying or have studied what courses.

The software application must be written in **Java**.

**Microsoft SQL Server** must be used for database management.

**Requirements**

The Student and Course entities must exist. There must also exist two (2) many-to-many relationships between them: Studies and has studied.

Requirements for registering:

*  Registration of Student
*  Registration of Course
*  Registration of Student on a Course
*  Registration of completed Course (has studied)

**System restrictions**
*  A student must not study courses with a total of more than 45 credits per semester (for grades B – A)
* Requirements for possible searches in the system
*  Find a student and her information
*  Find a course and its information
*  Show results for a given course (results being defined as: All students who have studied the
* course and their grades)
*  Fins all students who have not completed a certain course (I.e. students who are studying,
* but have not completed the course) - (for grades B – A)
*  Show the percentage of students who have received the grade A on a certain course (for
* grades B – A)
*  Show the result for a certain student on a certain course
*  Show information regarding the courses which have the highest throughput* (for grades B –
*Throughput is defined as the percentage of students who have completed the course, i.e. who have received the grade pass.

Requirements for deletion of data in the system (for grades B – A)
*  Remove a student
*  Remove a course
*  Remove a student from a course (studies relationship)