# DB Structure

## User
 Column | Type | Constraints
--- | --- | ---
userId | Number | PK
user | Varchar(80) | 
password | Varchar(80) | 
role | Varchar(80) | 
raceFk | Number | FK Race
checkpointFk | Number | FK Checkpoint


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
parcelFk | Number | FK Parcel, null
pickupFk | Number | FK Checkpoint
dropoffFK | Number | FK Checkpoint

## DeliveryCondition
Column | Type | Constraints
--- | --- | ---
deliveryConditionId | Number | PK
deliveryFk | Number | FK Delivery
previousDeliveryFk | Number | FK Delivery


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

## StockExchangeDispatch
Column | Type | Constraints
--- | --- | ---
taskFk | Number | FK Task
raceFk | Number | FK Race
price | Double |
counter | Number |

## RacerTask
Column | Type | Constraints
--- | --- | ---
racerTaskId | Number | PK
racerFk | Number | FK Racer
taskFk | Number | FK Task
pice | Number
startTime | DateTime | null
endTime | DateTime | null

## RacerDelivery
Column | Type | Constraints
--- | --- | ---
racerDeliveryId | Number | PK
racerTaskFk | Number | FK RacerTask
deliveryFk | Number | FK Delivery
pickupTime | DateTime | null
dopoffTime | DateTime | null



