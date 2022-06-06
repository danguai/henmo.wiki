## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | password | string | not null | 
 | firstName | string | not null | 
 | lastName | string | not null | 
 | email | string | not null, unique | 

## `Transactions`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | payer_id | integer | not null, foreign key, ref `Users` | 
 | receiver_id | integer | not null, foreign key, ref `Users` | 
 | pay_funds | integer | not null | 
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
 | user_id | integer | not null, foreign key, ref `Users` | 
 | friend_id | integer | not null, foreign key, ref `Users` | 


![Screen Shot 2022-05-11 at 4 36 03 PM](https://user-images.githubusercontent.com/87240318/167943159-31e3b3ff-96e1-4dca-96f2-205edb1ae431.png)



