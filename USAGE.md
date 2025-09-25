# CCRM System Operation Manual

## Command Reference Examples

### Student Profile Administration
```
1. Register New Student
   - Mandatory Fields: Student ID, Complete Name, Email Address
   Example: CREATE-STUDENT S001 "John Doe" john.doe@example.com

2. Display Student Records
   - Complete listing: SHOW-STUDENTS
   - Status-based filter: SHOW-STUDENTS ENROLLED

3. Modify Student Information
   Example: EDIT-STUDENT S001 EMAIL updated.email@example.com
```

### Academic Course Administration
```
1. Create Course Entry
   Example: CREATE-COURSE CS101 "Programming Fundamentals" 3 FALL CS

2. Display Course Catalog
   - Complete catalog: SHOW-COURSES
   - Department filter: SHOW-COURSES CS
   - Term filter: SHOW-COURSES FALL
```

### Registration Management
```
1. Student Course Registration
   Example: REGISTER S001 CS101

2. Grade Entry
   Example: ENTER-GRADE S001 CS101 A
```

## Data File Format Examples

### student_records.csv
```
studentId,completeName,emailAddress,enrollmentStatus
S001,John Doe,john.doe@example.com,ENROLLED
S002,Jane Smith,jane.smith@example.com,ENROLLED
```

### course_catalog.csv
```
courseId,courseName,creditHours,faculty,academicTerm,dept
CS101,Programming Fundamentals,3,PROF001,FALL,CS
CS102,Advanced Data Structures,4,PROF002,SPRING,CS
```

### registration_records.csv
```
studentId,courseId,registrationDate,finalGrade
S001,CS101,2023-09-01,A
S002,CS101,2023-09-01,B+
```