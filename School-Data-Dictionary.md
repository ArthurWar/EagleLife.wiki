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