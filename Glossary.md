* `Agenda`: A plan for the day or class period that provides a framework for class activities.
* `Assessment` - a means to collect evidence of student learning, consisting of unit of work a student performs to show evidence of learning; it has a Teacher, Subject, Module, Lesson, Type, the Exercise, and Resolution;
* `Assignment`: is one of Experiment, Test, Quiz, Essay, Questions, Essays, Problems, etc.; has a score.
* `Bellwork`: An assignment that gets students busy right away (sometimes called a "bell ringer," "do now," "energizer," or "opening activity").
- `Class`: has Learning Goals, Learning Outcomes;
* `Assessment Assignment` - An Assessment Tranche, Assigned to Students, covering a Module/Lesson, and including assigned and due date;
* `Assessment Catalog` - A collection of all the Assessments; Teacher can add Assessments;
* `Assessment Rubric` - a guide that lays out the performance expectations for an Assessment Type;
* Assessment Tranche - A non-empty collection of Assessments selected from the Assessment Catalog and used for an as Assignment to Course's Module / Lesson;
* `Assessment Type` -  One of Essay, Experiment, Extra Practice Problems,  Module Test, Quiz, Practice Problems, Review Questions, and Semester Final, which  are configured in the DB; it consists of the Assessment Type Name, the Teacher who defined it, and its Rubric; a Teacher can add a new Assessment Type;
* `Assignment Date`: The date when the Teacher assigned the Assessment to the Class;
* `Assignment Due`: The date when the students are to hand their Assignments to the Teacher;
* `Assignment Grade`: A scalar indicating the number of points a student earned on an Assessment, where 0 ≦ Score ≦ Value; the teacher assesses the Score as fractions of the Value (0, ¼, ⅓, ½, ⅔, ¾, 1) and the System will compute the actual Score based on the Value;
* `Assignment Value`: A scalar indicating the maximum number of points a student can earn on an Assessment; it has a default, and the Teacher ca configure it; for instance, a Problem Assessment Type might have a value of 1, whereas an Experiment 100; also, when Assigning it, the teach can change a particular  Problem Assessment to have a value of 4 points;
* `Class` - An instance of a Course, cresated by a Teacher, consisting of Modules and Lessons. For instance a Class in Physics would have a "Newton's Laws" Module, with "The First - Inertia" and the "The Second Law - Motion". A Module often lasts two weeks and a Lesson from one to three days.
* `Class Period` - A span of time at the end of which the Teacher delivers the enrolled Students their Grades and Evaluations;
* `Class Roster`: All the students granted permission to enroll in a Class.
* `Classroom` - a location where a Teacher and their Students gather to learn a Subject.
* `Course`: A subject of study required for a degree, to take another Course, passing the school year, etc.
* `Course Catalog`: A collection of all Courses; an Administrator or a Teacher can add a Course to the Course Catalog;  ([link](https://catalog.calpoly.edu/aboutthecatalog/), [link](https://www.coursestorm.com/blog/course-catalog-examples/), [link](https://learnexus.com/blog/course-catalog/))
* `Course Milestones` - a point in time during where the Students take a Milestone Test, the Teacher grades it, computes their Milestone Grade, and provides the each Student with their Milestone Grade and Evaluation. For example, a semester long Course might include to Mid-Quarter and two Quarterly Milestones, and one Semester Milestone.
*` Course, Approved Elective` - a course that students can choose from within the parameters set by their departments.
* `Course, Major`:  designed to provide competence in the professional field in which a degree is earned. It is usually offered by the academic department in which the degree program is offered, but it may include courses from other departments.
* `Course, Free Elective` - is a course that students can choose simply to pursue their own interests.
* `Course, General Education (GE)`:  course that provides a common foundation of knowledge for all undergraduate programs. GE requirements are described in detail on the General Education page.
* `Course, Prerequisite` - is one or more courses that must be completed, or other knowledge, skills, or standards that must be demonstrated, before a student is permitted to take certain courses. Prerequisites (if any) for a course are listed in the course's description in the catalog.
* `Course, Support` - provide background needed for major courses and are offered by departments other than the department in which the major is offered. For example, most majors in engineering and in the sciences require support courses in mathematics. Some degree programs do not include support courses.
* `Essay`: An Assessment, representing broad term to describe a short paper that a Student writes, in subjects like English Grammar, Literature, Science etc.
* `Evaluation` - The evidence of the student's learning
* `Experiment` - A hands on mean for students to reinforce a learning topic; the student starts with a topic, a question related to the topic, a hypothesis to be tested, a procedure to evaluate the hypothesis, the observations as the result of executing the procedure, the conclusion regarding whether the hypothesis is valid, and a report describing the experiment. The Teacher grades the student preparation for the experiment, the execution of the experiment, and the experiment report.
* `Experiment Report` - The Teacher grades the student preparation for the experiment, the execution of the experiment, and the experiment report.
* `Extra Credit` - a scalar representing a number of points the Teacher uses to augment a Module or Quarterly grade; it can be a raw value or a derived value;
* `Extra Credit Derived` - A scalar derived from the percent of one or more Assessment Grades;
* `Extra Credit Raw` - Point(s) the Teacher awards/deducts to/from a Student for their behavior(s)/effort;
* `Extra Problem`: An Assessment, requiring a solution consisting of steps related to a subject the student is learning, designed to reinforce learning and assess student progress; it is work above and beyond the normal Classwork, and is an excellent example of Extra Credit Raw;
* `Final Test` - An Assessment, at the end of a Semester, covering only the Semester's Subjects, consisting of weighted questions and problems;
* `Grade` - The Student Course Grade is an indicators of a student’s comprehension and mastery of the Subject, derived from standardized measures to evaluate academic performance while providing students valuable feedback to help them gauge their own understanding of course material and skill development; a score, between 0 and 100, or F and A+, calculated as one of: On Going Lesson Grade, Final Lesson Grade, On Going Module Grade, Final Module Grade, On Going Quarter Grade, Final Quarter Grade, On Going Semester Grade, Final Semester Grade, 
* `Learning Goals` - the Teacher writes broad statements to describe their Courses aims, e.g., “The Course will introduce students to the Laws of Motion and their  applications.”
* `Learning Objectives` - are statements of what the Teachers intends to cover in a learning experience. They tend to be, more specific than learning goals, not necessarily observable nor measurable, instructor-centered rather than student-centered, useful in helping you formulate more specific learning outcomes
* `Learning Outcome` - describes in observable and measurable terms what a student is able to do as a result of completing a learning experience (e.g., lesson, experiment, module). The more granular they are (closer to a lesson, the easier they are to measure)
* `Lesson`: A subset of a Module, usually covered in one to three days; its Assessments include Quizzes, Questions, Problems, Experiments, and Essays;
* `Lesson Session`: A day when the Teacher and Students cover a Lesson's topic;
* `Mid-Quarter` - A milestone between the start and end of a Quarter, where the Teacher evaluates Students' progress within the Quarter;
* `Milestone Evaluation` - A written Teacher assessment of a Student performance during the Milestone period;
* `Milestone Grade`: A number, between 0 and 100, computed using factors such as Tests (Final, Milestone / Module / Lesson), Reports (Experiment, Essays), and Extra Credits (Lesson, Module, and Milestone)
* `Milestone Period` - A period of time during a Course's period;
* `Module`: A subset of a Course's content, usually covered in two weeks of Classes, meaning that one semester consists of eight Modules;
* `Module Evaluation` - The evidence of the student's Module learning; the Teacher calculates it calculated by accounting for the Module Test, Module Assessments, Essays/Experiment Reports, and Extra Credits; it also includes the Teacher's written assessment of each students' performance. It has two derivations, Module Evaluation Ongoing and Module Evaluation Final;
* `Module Evaluation Final` - The Teacher uses the Module Test, Module Assessments, Essays/Experiment Reports, and Extra Credits (Raw and Derived) as factors to calculate the Module Evaluation Final;
* `Module Evaluation Ongoing` -  The Teacher uses a subset Assessment Evaluations, except the Module Test / Experiment / Essays) and Extra Credits Raw as a Module Test Proxy to calculate the Module Evaluation Ongoing;
* `Module Test`: An Assessment, at the end of a Module, covering only the Module's content, consisting of weighted questions and problems;
* `Problem`: An Assessment, requiring a solution consisting of steps related to a subject the student is learning, designed to reinforce learning and assess student progress;
* `Quarter` - One of four milestones between the start and end of a semester, where the Teacher grades the students' for quarter and uses said grades to calculate the student's semester grade;
* `Quarter Evaluation` - The evidence of the student's learning throughout the Quarter; it is calculated based on the grades of the Modules covered during the Quarter; it also includes the Teacher's written assessment of each students' performance;
* `Question`: An Assessment, in an interrogative form, addressed to a student, requiring full sentences, even a full paragraph, related to a subject the student is learning, designed to reinforce learning and assess student progress;
* `Semester`: One of two milestones between the start and end of the school year; the Teacher grades the students on a semester basis, and the students must have passing grades for the Teacher to certify that the student completed their semester studies satisfactorily.
* `Semester Evaluation` - The evidence of the student's learning throughout the semester; it is calculated based Quarter grades and the Semester Final; it also includes the Teacher's written assessment of each students' performance
* `Session` - An event where the teacher and the students gather in a classroom to teach / learn about a Lesson's subject.