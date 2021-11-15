# Sample State

   
```{
  entities: {
    listings: {
      1: {
        id: 1,
        hostId: 3,
        name: "The cut"
        description: "Quaint cottage sitting on the edge of a bluff",
        cost: "50 dollars per night",
        checkInTime: "Anytime after 3 PM",
        guests_allowed: 2,
        check_out_time: 'Sunrise'
     },
     2: {
        id: 2,
        hostId: 5,
        name: "cable car corner"
        description: "cramped apartment overlooking the cables",
        cost: "2000 dollars per night",
        checkInTime: "after 4 PM",
        guests_allowed: 1,
        check_out_time: '11 AM'
      }
     },
    users: {
      3: {
        id: 3,
        username: "somerset415"     
      },
      5: {
        id: 5,
        username: "matt__1"
      },
      2: {
        id: 2,
        username: "_jonathan_"      
      },
      6: {
        id: 6,
        username: "weston$%^"
      },
    },
    bookings: {
        1: {
           id: 1, 
           guestId: 6,
           listingID: 1,
           checkIn: 02/18/2020, 
           checkOut: 02/20/2020,
           guests: 2,
           totalPrice: $100,
        }
        2: {
           id: 2, 
           guestId: 2,
           listingID: 2,
           checkIn: 02/20/2020, 
           checkOut: 02/21/2020,
           guests: 1,
           totalPrice: $2000,
        }
     }
    reviews: {
        1: {
           id: 1, 
           listingId: 1,
           authorId: 6,
           date: 02/20/2020, 
           title: 'horrific'
           recommends: F
        }
        2: {
           id: 2, 
           listingId: 2,
           authorId: 2,
           date: 2/21/2020, 
           title: "sweet",
           helpful: 6,
           recommends: T
        }
       }
      },      
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    reviewForm: ["Description cannot be blank"],
    listingForm: ['Minimum nights cannot be 0']
  },
  session: { currentUserId: 3 }
}
