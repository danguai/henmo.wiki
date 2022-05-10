## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | username | string | not null, unique | 
 | password | string | not null | 
 | firstName | string | not null | 
 | lastName | string | not null | 
 | email | string | not null, unique | 

## `Outgoing`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | requester_id | integer | not null, foreign key, ref `Users` | 
 | payer_id | integer | not null, foreign key, ref `Users` | 
 | request_funds | integer | not null | 
 | message | string | not null | 

## `Incoming`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | payer_id | integer | not null, foreign key, ref `Users` | 
 | receiver_id | integer | not null, foreign key, ref `Users` | 
 | paid_funds | integer | not null | 
 | message | string | not null | 

## `Paid`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | outgoing_id | integer | not null, foreign key, ref `Outgoing` | 
 | incoming_id | integer | not null, foreign key, ref `Incoming` | 
 | paid | boolean | not null | 

## `Funds`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key, ref `Users` | 
 | amount | integer | not null |

## `Friends`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key, ref `Users` | 
 | friend_id | integer | not null, foreign key, ref `Users` | 

