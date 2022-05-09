FEATURES

# Feature 0 : USER AUTH
### Frontend
/login & /signup
### Backend
- `POST` `/api/session` : login
- `POST` `/api/users` : signup
- `GET` `/api/users/logout` : logout

# Feature 1 : TRANSACTIONS `OUTGOING (PAY)`
### Frontend
/outgoing & /outgoing/:out_id

### Backend
- `GET` `/api/outgoing` : list of outgoing transactions
- `GET` `/api/outgoing/:out_id` : get one outgoing transaction
- `POST` `/api/outgoing` : create a new outgoing transaction
- `UPDATE` `/api/outgoing/:out_id` : update an outgoing transaction
- `DELETE` `/api/outgoing/:out_id` : cancel outgoing transaction

# Feature 2 : TRANSACTIONS - INCOMING (REQUEST)
### Frontend
/incoming & /incoming/:in_id

### Backend
- `GET` `/api/incoming` : list of incoming transactions
- `GET` `/api/incoming/:in_id` : get one incoming transaction
- `POST` `/api/incoming` : create a new incoming transaction
- `UPDATE` `/api/incoming/:in_id` : update an incoming transaction
- `DELETE` `/api/incoming/:in_id` : cancel incoming transaction

Feature 3 : FUNDS
Frontend
/funds

Backend
GET => /api/funds/ => how much money is in the account
POST => N/A
PUT => /api/funds/ => update how much money is in the account
DELETE => N/A


Feature 4 : PAYMENT METHODS
Frontend

Backend
GET => /api/payments => list of payment methods
POST => /api/payments => add new payment method (Fake Hen Credit Card) 
UPDATE => /api/payments/:payment_id => update payment method (Fake Hen Credit Card) 
DELETE => /api/payment/:payment_id => delete payment method (Fake Hen Credit Card) 



Feature 5 : FRIENDS
Frontend
/friends

Backend
GET => /api/friends => list of friends
POST => /api/friends => add friend
DELETE => /api/friends/:friend_id => delete friend
 
