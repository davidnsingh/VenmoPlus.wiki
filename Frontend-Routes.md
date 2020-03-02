# Frontend Routes

Components are organized as follows:
* `Root`
  * `App`
     * `AccountSummary`
     * `NavBar`
     * `main component`
The following routes, defined in `App`, will render components in the `main component`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `user/:id`
  * `UserShow`
* `user/:id/friends`
  * `FriendsShow`
* `user/:id/payments/:paymentId`
  * `PaymentShow`
* `user/:id/payments/`
  * `PaymentIndex`
* `user/:id/payments/new`
  * `PaymentForm`
* `user/:id/payments/:paymentId/edit`
  * `PaymentForm`



