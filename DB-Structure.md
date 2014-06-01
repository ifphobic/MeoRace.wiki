# DB Structure

## User
 Column | Type | Constraints
--- | --- | ---
userId | Number | PK
user | Varchar(80) | 
password | Varchar(80) | 
role | Varchar(80) | 
raceFk | Number | FK Race

## Session
 Column | Type | Constraints
--- | --- | ---
sessionId | Varchar(42) | PK
userFk | Number | FK User
password | Varchar(80) | 
loginTime | Datetime | 
lastActive | Datetime |

## Race
 Column | Type | Constraints
--- | --- | ---
raceId | Number | PK
name | Varchar(255) | 
status | Enum(open, closed)

## Modules (???)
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
raceFk | Number | FK Race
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
raceFk | Number | FK

## Task
Column | Type | Constraints
--- | --- | ---
taskId | Number | PK
name | Varchar(255) | 
maxDuration | Number | null, [second]
currentPrice | Number | null
raceFk | Number | FK

## Delivery
Column | Type | Constraints
--- | --- | ---
deliveryId | Number | PK
taskFk | Number | FK Task

## Station
Column | Type | Constraints
--- | --- | ---
stationId | Number | PK
deliveryFk | Number | FK Action
checkpointFk | Number | FK Checkpoint
phase | Number | 
parcelFk | Number | FK Parcel, null
targetCheckpointFk | Number | FK Checkpoint, null

## StationCondition
Column | Type | Constraints
--- | --- | ---
stationId | Number | FK Station
previousStationIdFk | Number | FK Station


## RacerTask
Column | Type | Constraints
--- | --- | ---
racerTaskId | Number | PK
racerFK | Number | FK
taskFK | Number | FK Task
price | Number |
startTime | Timestamp | null
endTime | Timestamp | null
status | Enum(assigned, started, success, failed) | 

## RacerAction
Column | Type | Constraints
--- | --- | ---
raceractionId | Number | PK
racerTaskFk | Number | FK RacerTask
stationFk | Number | FK Station
time | Timestamp | 
canceledAt | Timestamp | null

