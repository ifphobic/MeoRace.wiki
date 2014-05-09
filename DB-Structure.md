# DB Structure

## Race
 Column | Type | Constraints
--- | --- | ---
raceId | Number | PK
name | Varchar(255) | 
status | Enum(open, closed)

## Modules
 Column | Type | Constraints
--- | --- | ---
raceFk | Number | FK Race
module | Varchar(255)
order | Number | 
type | Enum(page)


## Racer
Column | Type | Constraints
--- | --- | ---
racerId | Number | PK
racerNr | Number | 
name | Varchar(255) | 
city | Varchar(255) |
country | Varchar(255) |
email | Varchar(255) |
status | Enum(active|passive)

## Checkpoint
Column | Type | Constraints
--- | --- | ---
checkpointId | Number | PK
name | Varchar(255) |
manned | Boolean | 

## Parcel
Column | Type | Constraints
--- | --- | ---
parcelId | Number | PK
name | Varchar(255) |
description | Varchar(255) |

## Assignment
Column | Type | Constraints
--- | --- | ---
assignementId | Number | PK
name | Varchar(255) | 
maxDuration | Number | null, [second]
currentPrice | Number | null

## Action
Column | Type | Constraints
--- | --- | ---
actionId | Number | PK
chekckpointFk | Number | FK Checkpoint
phase | Number | 

## Delivery
Column | Type | Constraints
--- | --- | ---
deliverId | Number | PK
sourceActionFk | Number | FK Action
targetActionFk | Number | FK Action
parcelFk | Number | FK Parcel


## RacerAssignment
Column | Type | Constraints
--- | --- | ---
racerAssignmentId | Number | PK
racerFK | Number | FK
assingmentFK | Number | FK Assignment
price | Number |
startTime | Timestamp | null
endTime | Timestamp | null
status | Enum(assigned, started, success, failed) | 

## RacerAction
Column | Type | Constraints
--- | --- | ---
racerActionId | Number | PK
racerAssignmentFk | Number | FK RacerAssignment
actionFk | Number | FK Action
time | Timestamp | 
canceledAt | Timestamp | null

