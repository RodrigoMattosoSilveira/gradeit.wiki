# Person
```Go
type Person struct {
   Id         uint64
   Name       string
   Email      string
   Phone      string
   Password   string
}
```
# Course
```Go
type Course struct {
   Id         uint64
   Name       string
   Topic      string
   Code       string
   GradeLevel string // one of [K, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
}
```
# Assessment Type
Move it to configurations?
```Go
type Course struct {
   Id         uint64
   Name       string
}
```