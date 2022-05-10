# F0: USER AUTH
### Frontend
/login & /signup
### Backend
- `POST` `/api/session` : login
- `POST` `/api/users` : signup
- `GET` `/api/users/logout` : logout

# F1: OUTGOING PAYMENTS `PAY`
### Frontend
/outgoing & /outgoing/:out_id

### Backend
- `GET` `/api/outgoing` : list of outgoing transactions
- `GET` `/api/outgoing/:out_id` : get one outgoing transaction
- `POST` `/api/outgoing` : create a new outgoing transaction
- `PUT` `/api/outgoing/:out_id` : update an outgoing transaction
- `DELETE` `/api/outgoing/:out_id` : cancel outgoing transaction

# F2: COMMENTS
### Frontend
/comments & /comments/:comment_id

### Backend
- `GET` `/api/comments` : list of comments
- `GET` `/api/comments/:comment_id` : get one comment
- `POST` `/api/comments` : create a new comment
- `PUT` `/api/comments/:comment_id` : update a comment
- `DELETE` `/api/comments/:comment_id` : cancel a comment

# F3: FRIENDS
### Frontend
/friends & /friends/:friend_id

### Backend
- `GET` `/api/friends` : list of friends
- `POST` `/api/friends` : add friend
- `DELETE` `/api/friends/:friend_id` : delete friend
 