```{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'Brian',
        lastName: 'Fitzgerald',
        emailAddress: 'bfitz22@gmail.com',
      }
      2: {
        id: 2,
        firstName: 'Stephanie',
        lastName: 'Yook',
        emailAddress: 'campingqueen42@yahoo.com',
      }
    }
    
    listings: {
      3: {
        id: 3,
        hostId: 1,
        title: 'Huzzah Valley',
        description: 'Float trip country',
        price: 30,
        location: mid-Missouri,
        petsAllowed: true,
        campfiresAllowed: true,
        isWater: true,
        isToilets: true, 
        isShowers: true, 
        isWifi: false,
        maxCapacity: 7
      }
    }
    
    bookings: {
      4: {
        id: 4,
        guestId: 2,
        listingId: 3,
        checkIn: April 20,
        checkOut: April 22,
        cancelDate: April 18,
        numGuests: 3
      }
    }
    
    activities: {
      5: {
        id: 5,
        listingId: 3,
        hiking: true,
        biking: false,
        swimming: true,
        fishing: true,
        horsebackRiding: false,
        climbing: false
      }
    }
    
    listing_photos: {
      6: {
        id: 6,
        listingId: 3,
        imgUrl: './images/huzzah_valley.png'
      }
    }
    
    reviews: {
      7: {
        id: 7,
        author_id: 2,
        listing_id: 3,
        body: 'Hoorah for the Huzzah'
      }
    }
  },
  
  session: {
    id: 1
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username or password"],
    createReview: ["Comment cannot be blank"],
    createBooking: ["Please select number of guests that will be staying"]
  }
}
    
         

        