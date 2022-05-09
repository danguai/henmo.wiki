## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | username | string | not null, unique | 
 | password | string | not null | 
 | firstName | string | not null | 
 | lastName | string | not null | 
 | email | string | not null, unique | 
 | funds | integer | not null | 

## `Outgoing`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | requester_id | integer | not null, foreign key | 
 | payer_id | integer | not null, foreign key | 
 | request_funds | integer | not null | 
 | fund_type | string | not null | 
 | message | string | not null | 
- requester_id references Users Table `users.id`
- payer_id references Users Table `users.id`

## `Incoming`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | payer_id | integer | not null, foreign key | 
 | receiver_id | integer | not null, foreign key | 
 | pay_funds | integer | not null | 
 | fund_type | string | not null | 
 | message | string | not null | 
- receiver_id references Users Table `users.id`
- payer_id references Users Table `users.id`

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

## `Payment Method`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | user_id | integer | not null, foreign key | 
 | chickens | select | not null | 
 | dogs | select | not null | 
 | cats | select | not null | 
- user_id references Users Table `users.id`

