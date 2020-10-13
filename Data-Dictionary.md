# Relevant Table Information

The project has six tables: Division, Leader, School, SmallGroup, Student, and TeenMom.

In order for data to be properly filled out, information for divisions and small groups must be entered first before the remaining four tables, as these have foreign keys which Leader, School, Student, and TeenMom all rely on to function properly.

# Division Data Dictionary
## DID

**Internal Name**  
DID

**External Name**  
Division ID

**Type of Data**  
int

**Description**  
Unique identifier for divisions (Young Life [1], College Young Life [2], WyldLife [3], Young Lives [4])

**Size, Decimal Places**  
(1,0)

**Key**  
Primary Key

***

## DName

**Internal Name**  
DName

**External Name**  
Division Name

**Type of Data**  
nchar

**Description**  
Names for each division of Young Life.

**Size, Decimal Places**  
(20,0)

**Key**  
N/A

# Leader Data Dictionary
## LID

**Internal Name**  
LID

**External Name**  
Leader ID

**Type of Data**  
int

**Description**  
Unique identifier for leaders.

**Size, Decimal Places**  
(4,0)

**Key**  
Primary Key