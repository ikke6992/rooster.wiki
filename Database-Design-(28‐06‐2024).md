# Entity Relationship Diagram
<img width="660" alt="ERD Diagram" src="https://github.com/ikke6992/rooster/assets/9382586/7cbdb217-8b53-4d89-a856-3b74bd7f5e53">

This ERD shows the initial design on how to structure the database for this Scheduling application. The key challenge here is how to plan each Scheduledday, and underneath I will explain how we plan for these tables to help us do so.

## Scheduledday
A Scheduledday consists of the Lesson to be held in a Classroom on a specific date. Since this is subject to change we have decided to keep this a separate table in the database despite having a one-to-one relationship with a Lesson for clarity's sake.

## Lesson
A Lesson contains the information required to determine when and where this lesson can be held. It contains a Group, a Teacher and whether it's a practicum. Is-practicum is needed to be compared with whether a Classroom is suitable for practicum in order to determine where to place the Lesson.

## Classroom
A Classroom has a maximum capacity and tells us whether it has a beamer and is intended for practicum. The capacity is compared with the number of students in a Group to determine whether a Lesson for that Group can be held in this Classroom. A Lesson that isn't a practicum can be placed in a Classroom intended for-practicum (though this is not preferred), but not if that Classroom doesn't have a beamer.

## Group
A Group is a number of students following the same Lessons. It consists of a group number, the Field the students are studying, a color to represent the Group in the visual representation of the Schedule, the number of students in this Group, the number of weeks it will partake in every phase of the course, and the Teachers that will teach Lessons for this Group. The weeks are necessary to calculate how many lessons need to be planned for this Group based on the number of days per week they have Lessons in each phase.

## Field
A Field consists of the name of the Field, and the amount of days per week this Field has Lessons in each phase.

## Teacher
A Teacher has a name and its availability. A Teacher is linked to the Groups it teaches, and to each Lesson it will teach, which is necessary to prevent planning Lessons when either the Teacher is not available or the Teacher is already teaching in another Lesson.