# Project Requirements

## User Entity
* Id (Long) (in Base Entity)
* First Name (String)
* Last Name (String)
* Job Title (Enum)
* Email (String)
* Password (String)
* Projects (Set of Projects)

## Task Entity
* Id (Long) (in Base Entity)
* Title (String)
* Description (String)
* Task Label (Enum)
* CreatedAt (Date)
* ModifiedAt (Date)
* Deadline (Date)
* Users (Set of User)
* Project (Project)

## Project Entity
* Id (Long) (in Base Entity)
* Title (String)
* Description (String)
* CreatedAt (Date)
* ModifiedAt (Date)
* Deadline (Date)
* Tasks (Set of Task)
* Users (Set of User)

