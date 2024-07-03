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
```Go
type Assessment struct {
  Id int64
  TeacherId int64
  CourseId int64
  AssessmentTypeId int64
  Question string
  Rubric string
  Answer string   
}
```