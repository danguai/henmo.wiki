## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | password | string | not null | 
 | firstName | string | not null | 
 | lastName | string | not null | 
 | email | string | not null, unique | 

## `Outgoings`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | receiver_id | integer | not null, foreign key, ref `Users` | 
 | request_funds | integer | not null | 
 | message | string | not null | 
 | paid | boolean | not null | 

## `Comments`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | outgoing_id | integer | not null, foreign key, ref `Outgoings` | 
 | user_id | integer | not null, foreign key, ref `Users` | 
 | message | string | not null | 

## `Friends`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | friend_id | integer | not null, foreign key, ref `Users` | 

![Screen Shot 2022-05-11 at 4 01 59 PM](https://user-images.githubusercontent.com/87240318/167936399-c8b01502-a478-455f-b532-a3f0d3470088.png)



