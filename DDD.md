* [Entities]() - Mutable Identifiable Structs
  * [Person](https://github.com/RodrigoMattosoSilveira/gradeit/wiki/Person)
  * [Course](https://github.com/RodrigoMattosoSilveira/gradeit/wiki/Course)
  * [Assessment Type](https://github.com/RodrigoMattosoSilveira/gradeit/wiki/Assessment-Type) (move it to configuration?)
* [Value Objects]()
* [Aggregates](https://github.com/RodrigoMattosoSilveira/gradeit/wiki/DDD-Aggregates)
* [Services]()
* [Repository]()
# Discussion
## Classes, Students, Assessments and Assignments
* A _Class_ is an instance of a Course;
* A _Student_ signs up and studies a Class topic and performs the Class's Assignments;
* An _Assessment_ is part of a Course and is a means to collect evidence of student learning consisting of a collection of _Assessment Items_, units of work—one of Essay, Experiment, Extra Practice Problems, Module Test, Quiz, Practice Problems, Review Questions, Semester Final; Assessments are also part of a _Module_ and _Lesson_.
* An _Assignment_ is part of a Class; derived from an Assessment and its Assessment Items, is a collection of Assignment Items handed to Students with an explicit rubric, due date and time, value (points, weight), and grade, often as one of the fractions: 0, ¼, ⅓, ½, ⅔, ¾, 1. 
* A Course has Assessments;
* Assessments have Assessment Items; 
* Assessment Items have Questions, Rubrics, and Answers; 
* A Class has:
  * Periods;
  * Assignments have:
    * Assignments Items, which inherit from Assessment Items and have delivered and due date/Time, value (points, weight), and grade; 
  * A Student has:
    * Assignments Items;
    * Ongoing and Final Period Grades;