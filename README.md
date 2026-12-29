# SkillHub Training Academy

A Java web application for course enrolment and attendance. **Students** manage their enrolments, **trainers** record attendance for assigned classes and **administrators** manage the academy and print reports.

## Correcting attendance

<img src="./attendance.svg" width="100%" alt="A trainer corrects Late to Present. The same attendance record is updated.">

Suppose a trainer marks a student late and then realises the student was on time. Adding a second entry would make the register ambiguous.

I use the **student, course and date** to identify the record. The attendance service checks the trainer’s assignment and the session date before saving the correction. A JUnit test checks both outcomes — the status becomes *Present* and the number of records stays the same.

## Enrolment rules

| Situation | Service behaviour |
| --- | --- |
| A student enrols in the same class twice | Reject the duplicate. |
| A course has reached its capacity | Prevent another enrolment. |
| A student rejoins after cancelling and a place is available | Reactivate the existing record. |

## Design choices

**Java and Jakarta EE** handle requests through servlets and filters. JSP, JSTL and Bootstrap render the role-specific screens. The service layer holds the rules so JUnit 5 can exercise them independently of the browser.

**In-memory storage** makes the demo easy to reset. Restarting Tomcat restores the sample data, so this version is intended for demonstrations. A live academy would need persistent storage.

The source code is private. This case study describes the design and test scenarios.

[More work by Dileni](https://github.com/DileniUDW) · [Explore StyleX](https://github.com/DileniUDW/StyleX-Project)

