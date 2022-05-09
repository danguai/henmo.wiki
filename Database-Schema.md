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
 | requester_id | integer | not null, foreign key | 
 | payer_id | integer | not null, foreign key | 
 | request_chickens | integer | not null | 
 | message | string | not null | 
- requester_id references Users Table `users.id`
- payer_id references Users Table `users.id`

## `Incoming`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | payer_id | integer | not null, foreign key | 
 | receiver_id | integer | not null, foreign key | 
 | pay_chickens | integer | not null | 
 | message | string | not null | 
- payer_id & receiver_id references users.id

## `Friends`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key | 
 | friend_id | integer | not null, foreign key | 
- user_id & friends_id references users.id