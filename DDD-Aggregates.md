# Administrator
```Go
type Administrator struct {
  Id int64
  Person int64
}
```
# Teacher
```Go
type Teacher struct {
  Id int64
  Person int64
}
```
# Student
```Go
type Teacher struct {
  Id int64
  Person int64
}
# Parent
```Go
type Teacher struct {
  Id int64
  Person int64
  Students []Student
}
```
# Class
```Go
type Class struct {
  Id int64
  TeacherId int64
  CourseId int64
  State string // (Enrollment, Underway, Closed)
  Start time.Date
  End.  time.Date
  Students []Student
  Periods []Period
}
```
# Assessment
We will need AssessmentItem to build Assessment Trech
```Go
type Assessment struct {
  Id int64
  TeacherId int64
  CourseId int64
  AssessmentTypeId int64
  Question string
  Rubric string // does it belong here, or as a reference to an entry in ClassRubrics?
  Answer string   
}
```

# Module
```Go
type Module struct {
  Id int64
  CourseId int64
  Name string
  StartDate time.Date
  PlannedEndDate time.Date
  ActualEndDate time.Date
}
```
# Lesson
```Go
type Lesson struct {
  Id int64
  ModuleId int64
  Name string
  StartDate time.Date
  PlannedEndDate time.Date
  ActualEndDate time.Date
}
```
# Assignment (has a grade)
```Go
type Assignment struct {
  Id int64
  ClassId int64
  ModuleId int64
  LessonId int64
  Student int64
  Items []Assessment(Trench)
  AssignmentDate time.Date
  DueDate time.Date
}
```