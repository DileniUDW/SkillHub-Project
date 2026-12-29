# SkillHub Training Academy

**A Java web application for managing courses, enrolments and attendance.**

SkillHub gives students, trainers and administrators different views of the same course. A student enrols in a course, the assigned trainer marks attendance and the student can check their own record.

## Who can do what?

| Role | Features |
| --- | --- |
| Student | Browse active courses, enrol or cancel, and review personal attendance. |
| Trainer | View assigned classes and mark attendance for enrolled students. |
| Administrator | Manage students, trainers and courses, assign trainers and print a system report. |

## How it works

Jakarta Servlets handle requests and JSP pages render the interface. Filters enforce role permissions. The application keeps sample data in Java collections, so restarting the server resets the demo.

**Stack** · Java 11 · Jakarta EE 10 · JSP · JSTL · Bootstrap 5 · Chart.js · Apache Tomcat 10.1 · Maven · JUnit 5

This public overview describes the application. The source repository is private.