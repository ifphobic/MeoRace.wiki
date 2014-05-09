# DB Structure

## Race
 Column | Type | Constraints
--- | --- | ---
raceId | Number | PK
name | Varchar(255) | 
status | Enum(open, closed)

## Modules
raceIdFk | Number | FK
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

## Checkpoint
Column | Type | Constraints
--- | --- | ---
checkpointId | Number | PK
name | Varchar(255) |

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
