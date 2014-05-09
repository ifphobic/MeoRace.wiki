# DB Structure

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

