# Database Schema
## Diagram Visual
![Schema](https://i.postimg.cc/FRCbr0T1/Screen-Shot-2021-03-30-at-12-51-23-PM.png)


## Swimmers
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| username | string | Not Null| unique
| firstName | string | Not Null, 30 chars or less |
| lastName | string | Not Null, 30 chars or less |
| parent_email | string | Not Null, Unique, 50 chars or less |
| team_id | integer | Not Null
| password | string.binary | Not Null |

### Model Associations:
* Unique index on `[email]`
* Swimmers `one-to-many` `Goals` association.
* Swimmers `one-to-many` `Surveys` association.
* Swimmers `many-to-one` `Team` association.
* Swimmers `one-to-many` `Comments` association.
* Swimmers 'one-to-many' 'Posts' association

## Coaches
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| username | string | Not Null| unique
| firstName | string | Not Null, 30 chars or less |
| lastName | string | Not Null, 30 chars or less |
| email | string | Not Null, 50 chars or less |
| team_id | integer | Not Null
| password | string.binary | Not Null |

### Model Associations:
* Coaches `many-to-one` `Team` association.
* Coaches `one-to-many` `Comments` association.
* Coaches 'one-to-many' 'Posts' association

## Team
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| team_name | string | Not Null| 
| team_logo | string | Not Null |
| location | string | Not Null, 255 chars or less |


### Model Associations:
* Team `one-to-many` `Coaches` association.
* Team 'one-to-many' 'Swimmers' association

## Comments
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| team_id | string | Not Null| 
| coach_id | integer |
| swimmers_id | integer |
| post_id | integer | Not Null |
| comment | string | Not Null, 255 chars or less |


### Model Associations:
* Comment 'many-to-one' 'Coaches' association
* Comment 'many-to-one' 'Swimmers' association
* Comment 'many-to-one' 'Team' association
* Comment 'many-to-one' 'Post' association

## Posts
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| team_id | string | Not Null| 
| coach_id | integer |
| swimmers_id | integer |
| post | string | Not Null, 255 chars or less |
| post_media | string | 


### Model Associations:
* Posts 'many-to-one' 'Coaches' association
* Posts 'many-to-one' 'Swimmers' association
* Posts 'many-to-one' 'Team' association
* Posts 'one-to-many' 'Comments' association

## Goals
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| swimmers_id | integer |
| goal | string | Not Null, 1000 chars or less |
| isCompleted | boolean | Not Null |


### Model Associations:
* Goals 'many-to-one' 'Swimmers' association

## Surveys
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| survey_details_id | int | Not Null| 
| swimmer_id | integer | Not Null |
| isCompleted | boolean | Not Null |
| answer_one | integer | Not Null |
| answer_two | integer | Not Null |
| answer_three | integer | Not Null |
| answer_four | string | null |
| created_at | timestamp |


### Model Associations:
* Surveys 'many-to-one' 'Survey_details' association
* Surveys 'many-to-one' 'Swimmers' association

## Survey_Details
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| title | string | Not Null| 
| field_one | integer | Not Null |
| field_two | integer | Not Null |
| field_three | integer | Not Null |
| field_open | string | null |



### Model Associations:
* Surveys 'many-to-one' 'Survey_details' association
* Surveys 'many-to-one' 'Swimmers' association
