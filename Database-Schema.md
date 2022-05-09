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
 | request_funds | integer | not null | 
 | message | string | not null | 
- requester_id references Users Table `users.id`
- payer_id references Users Table `users.id`

## `Incoming`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | payer_id | integer | not null, foreign key | 
 | receiver_id | integer | not null, foreign key | 
 | paid_funds | integer | not null | 
 | message | string | not null | 
- payer_id references Users Table `users.id`
- receiver_id references Users Table `users.id`

## `Paid`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | outgoing_id | integer | not null, foreign key | 
 | incoming_id | integer | not null, foreign key | 
 | paid | boolean | not null | 
- outgoing_id references Users Table `outgoing.id`
- incoming_id references Users Table `incoming.id`

## `Funds`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key | 
 | amount | integer | not null |
- user_id references Users Table `users.id`

## `Friends`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key | 
 | friend_id | integer | not null, foreign key | 
- user_id references Users Table `users.id`
- friend_id references Users Table `users.id`
