FEATURES

# F0: USER AUTH
### Frontend
/login & /signup
### Backend
- `POST` `/api/session` : login
- `POST` `/api/users` : signup
- `GET` `/api/users/logout` : logout

# F1: OUTGOING CHICKENS `PAY`
### Frontend
/outgoing & /outgoing/:out_id

### Backend
- `GET` `/api/outgoing` : list of outgoing transactions
- `GET` `/api/outgoing/:out_id` : get one outgoing transaction
- `POST` `/api/outgoing` : create a new outgoing transaction
- `PUT` `/api/outgoing/:out_id` : update an outgoing transaction
- `DELETE` `/api/outgoing/:out_id` : cancel outgoing transaction

# F2: INCOMING CHICKENS `REQUEST`
### Frontend
/incoming & /incoming/:in_id

### Backend
- `GET` `/api/incoming` : list of incoming transactions
- `GET` `/api/incoming/:in_id` : get one incoming transaction
- `POST` `/api/incoming` : create a new incoming transaction
- `PUT` `/api/incoming/:in_id` : update an incoming transaction
- `DELETE` `/api/incoming/:in_id` : cancel incoming transaction

# F3: CHICKENS
### Frontend
/funds

### Backend
- `GET` `/api/funds/` : how many chickens are in the account
- `POST` `N/A`
- `PUT` `/api/funds/` : update how many chickens are in the account
- `DELETE` `N/A`

# F4: FRIENDS
### Frontend
/friends

### Backend
- `GET` `/api/friends` : list of friends
- `POST` `/api/friends` : add friend
- `DELETE` `/api/friends/:friend_id` : delete friend
 
# F5: PAYMENT METHODS
### Frontend
/pay_method

### Backend
- `GET` `/api/payments` : list of payment methods
- `POST` `/api/payments` : add new payment method (birds) 
- `PUT` `/api/payments/:payment_id` : update payment method (birds) 
- `DELETE` `/api/payment/:payment_id` : delete payment method (birds) 
