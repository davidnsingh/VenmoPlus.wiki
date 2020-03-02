## HTML
*  `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns username, info, payments?
* `POST /api/users`    - sign up user

### `session`
* `POST /api/session`   -   (log in)
* `DELETE /api/session` -   (log out)

### `payment`
* `GET /api/payments/:id` - displays payment summary
* `POST /api/payments` - see all payments, create a new payment
* `PATCH /api/payments/:id` - make payment
* `DELETE /api/payments/:id`- complete payment/cancel it

### `friends`
* `POST /api/users/:id/friends` - displays all friends, search new friends
* `GET /api/users/:id/friends/:id` - shows your transactional history with friend
* `DELETE /api/users/:id/friends/:id` - delete friend
