Sample State
```js
    {
     entities: {
      users: {
        1: {
          id: 1,
            username: "bob",
              email: 'bob@gmail.com,        
        },
        2: {
          id: 2,
            username: "bill",
              email: 'bill@gmail.com,        
        },
        3: {
          id: 3,
            username: "carl",
              email: 'carl@gmail.com,        
        },
        4: {
          id: 4,
            username: "dave",
              email: 'dave@gmail.com,        
        }
      },
      currentUser: { id: 1 },

      displayBoard: {
        paymentsPending: 3,
        balance: 1200.50,
        amountOwed: 350,
        amountYouAreOwed: 150
      },

      paymentsOwed: {
        1: { 
          amount: 50,
          description: 'pizza',
          payment_date: '02-22-2020',
          author_id: 2,
          recipient_id: 1,
          paid: false
        }
        2: { 
          amount: 25,
          description: 'cleaning supplies',
          payment_date: '02-29-2020',
          author_id: 5,
          recipient_id: 1,
          paid: true
        }
      },

      paymentsReceive: {
        4: { 
          amount: 10,
          description: 'eggs and milk',
          payment_date: '02-15-2020',
          author_id: 1,
          recipient_id: 3,
          paid: false
        }
      }

      comments: {
        1: {
          comment_id: 1,
          comment: "Can't believe how much we ate!",
          user_id: 1,
          payment_id: 1
        }
      },

      likes: {
        1: {
          like_id: 1,
          user_id: 1,
          payment_id: 1
        }
      }

     friends: {
      1: { user_id: 3 },
      2: { user_id: 4 }
     }
    },

     ui: {
      loading: true / false
     },

     errors: {
      login: ["Incorrect username/password combination"],
      paymentForm: ["Amount cannot be blank"],
     },

     session: { currentUserId: 25 }
    }
```
