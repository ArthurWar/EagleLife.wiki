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