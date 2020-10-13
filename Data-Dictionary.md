# Relevant Table Information

The project has six tables: Division, Leader, School, SmallGroup, Student, and TeenMom.

In order for data to be properly filled out, information for divisions and small groups must be entered first before the remaining four tables, as these have foreign keys which Leader, School, Student, and TeenMom all rely on to function properly.

# Division Data Dictionary
## DID

**Internal Name**  
`DID`

**External Name**  
`Division ID`

**Type of Data**  
`int`

**Description**  
`Unique identifier for divisions (Young Life [1], College Young Life [2], WyldLife [3], Young Lives [4])`

**Key**  
`Primary Key`

***

## DName

**Internal Name**  
`DName`

**External Name**  
`Division Name`

**Type of Data**  
`nchar`

**Description**  
`Names for each division of Young Life.`

**Size, Decimal Places**  
`(20,0)`

# Leader Data Dictionary
## LID

**Internal Name**  
`LID`

**External Name**  
`Leader ID`

**Type of Data**  
`int`

**Description**  
`Unique identifier for leaders.`

**Key**  
`Primary Key`

***

## LName

**Internal Name**  
`LName`

**External Name**  
`Leader Name`

**Type of Data**  
`nchar`

**Description**  
`Names for leaders. Used in search queries.`

**Size, Decimal Places**  
`(25,0)`

***

## LEmail

**Internal Name**  
`LEmail`

**External Name**  
`Leader Email`

**Type of Data**  
`nchar`

**Description**  
`Email address contact info for leaders.`

**Size, Decimal Places**  
`(50,0)`

***

## LPhone

**Internal Name**  
`LPhone`

**External Name**  
`Leader Phone`

**Type of Data**  
`nchar`

**Description**  
`Phone number contact info for leaders.`

**Size, Decimal Places**  
`(20,0)`

***

## LDivisionCode

**Internal Name**  
`LDivisionCode`

**External Name**  
`Leader Division Code`

**Type of Data**  
`int`

**Description**  
`Code for associating leaders with a specific division.`

**Key**  
`Foreign Key to Division`

# School Data Dictionary
## ScID

**Internal Name**  
`ScID`

**External Name**  
`School ID`

**Type of Data**  
`int`

**Description**  
`Unique identifier for schools.`

**Key**  
`Primary Key`

***

## ScName

**Internal Name**  
`ScName`

**External Name**  
`School Name`

**Type of Data**  
`nchar`

**Description**  
`Names for schools.`

**Size, Decimal Places**  
`(20,0)`

***

## ScLocation

**Internal Name**  
`ScLocation`

**External Name**  
`School Location`

**Type of Data**  
`nchar`

**Description**  
`Location for a school's meetings.`

**Size, Decimal Places**  
`(20,0)`

***

## ScTime

**Internal Name**  
`ScTime`

**External Name**  
`School Time`

**Type of Data**  
`nchar`

**Description**  
`Time of a school's meetings.`

**Size, Decimal Places**  
`(10,0)`

***

## ScAttendance

**Internal Name**  
`ScAttendance`

**External Name**  
`School Attendance`

**Type of Data**  
`nchar`

**Description**  
`Number of attendees at a school.`

**Size, Decimal Places**  
`(10,0)`

***

## ScDivisionCode

**Internal Name**  
`ScDivisionCode`

**External Name**  
`School Division Code`

**Type of Data**  
`int`

**Description**  
`Code for associating a school with a specific division.`

**Key**  
`Foreign Key to Division`

***

## ScLeaderCode

**Internal Name**  
`ScLeaderCode`

**External Name**  
`School Leader Code`

**Type of Data**  
`int`

**Description**  
`Code for associating a school with a specific leader.`

**Key**  
`Foreign Key to Leader`

***

# SmallGroup Data Dictionary
## SmID

**Internal Name**  
`SmID`

**External Name**  
`Small Group ID`

**Type of Data**  
`int`

**Description**  
`Unique identifier for small groups.`

**Key**  
`Primary Key`

***

## SmLocation

**Internal Name**  
`SmLocation`

**External Name**  
`Small Group Location`

**Type of Data**  
`nchar`

**Description**  
`Meeting location for a specific small group.`

**Size, Decimal Places**  
`(20,0)`

***

## SmTime

**Internal Name**  
`SmTime`

**External Name**  
`Small Group Time`

**Type of Data**  
`nchar`

**Description**  
`Meeting time for a specific small group.`

**Size, Decimal Places**  
`(10,0)`

***

## SmDivisionCode

**Internal Name**  
`SmDivisionCode`

**External Name**  
`Small Group Division Code`

**Type of Data**  
`int`

**Description**  
`Code for associating a small group with a specific division.`

**Key**  
`Foreign Key to Division`

***

# Student Data Dictionary
## StID

**Internal Name**  
`StID`

**External Name**  
`Student ID`

**Type of Data**  
`int`

**Description**  
`Unique identifier for students.`

**Key**  
`Primary Key`

***

## StName

**Internal Name**  
`StName`

**External Name**  
`Student Name`

**Type of Data**  
`nchar`

**Description**  
`Names for students. Used in search queries.`

**Size, Decimal Places**  
`(25,0)`

***

## StEmail

**Internal Name**  
`StEmail`

**External Name**  
`Student Email`

**Type of Data**  
`nchar`

**Description**  
`Email address contact info for students.`

**Size, Decimal Places**  
`(50,0)`

***

## StPhone

**Internal Name**  
`StPhone`

**External Name**  
`Student Phone`

**Type of Data**  
`nchar`

**Description**  
`Phone number contact info for students.`

**Size, Decimal Places**  
`(20,0)`

***

## StSchool

**Internal Name**  
`StSchool`

**External Name**  
`Student School`

**Type of Data**  
`nchar`

**Description**  
`School associated with a specific student.`

**Size, Decimal Places**  
`(20,0)`

***

## StLeaderCode

**Internal Name**  
`StLeaderCode`

**External Name**  
`Student Leader Code`

**Type of Data**  
`int`

**Description**  
`Code for associating a student with a specific leader.`

**Key**
`Foreign Key to Leader`

***

## StHasGroup

**Internal Name**  
`StHasGroup`

**External Name**  
`Student Has Group?`

**Type of Data**  
`int`

**Description**  
`Check for if a student does [1] or does not [0] have a group.`

***

## StGroupCode

**Internal Name**  
`StGroupCode`

**External Name**  
`Student Group Code`

**Type of Data**  
`int`

**Description**  
`Code for associating a student with a specific group (if applicable).`

**Key**  
`Foreign Key to SmallGroup`

***

# TeenMom Data Dictionary
## TID

**Internal Name**  
`TID`

**External Name**  
`Teen Mom ID`

**Type of Data**  
`int`

**Description**  
`Unique identifier for teen moms.`

**Key**  
`Primary Key`

***

## TName

**Internal Name**  
`TName`

**External Name**  
`Teen Mom Name`

**Type of Data**  
`nchar`

**Description**  
`Names for teen moms.`

**Size, Decimal Places**  
`(20,0)`

***

## TPhone

**Internal Name**  
`TPhone`

**External Name**  
`Teen Mom Phone`

**Type of Data**  
`nchar`

**Description**  
`Phone number contact info for teen moms.`

**Size, Decimal Places**  
`(20,0)`

***

## TDivisionCode

**Internal Name**  
`TDivisionCode`

**External Name**  
`Teen Mom Division Code`

**Type of Data**  
`int`

**Description**  
`Code for associating teen moms with a specific division.`

**Key**  
`Foreign Key to Division`