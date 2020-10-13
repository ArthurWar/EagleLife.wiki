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