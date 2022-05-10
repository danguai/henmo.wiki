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
 | requester_id | integer | not null, foreign key, ref `Users` | 
 | payer_id | integer | not null, foreign key, ref `Users` | 
 | request_funds | integer | not null | 
 | message | string | not null | 
 | paid | boolean | not null | 

## `Comments`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | outgoing_id | integer | not null, foreign key, ref `Outgoings` | 
 | user_id | integer | not null, foreign key, ref `Users` | 
 | title | string | not null | 
 | message | string | not null | 

## `Friends`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key, ref `Users` | 
 | friend_id | integer | not null, foreign key, ref `Users` | 

![Screen Shot 2022-05-10 at 1 00 52 PM](https://user-images.githubusercontent.com/87240318/167683156-6e16b061-ce24-4844-ba68-feffdefdb7e1.png)

