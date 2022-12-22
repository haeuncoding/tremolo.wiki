```javascript
{
  entities: {
    listings: {
      1: {
        id: 1,
        listerId: 4,
        makeId: 8,
        categoryId: 1,
        listingTitle: "Schocter Guitar Oman-7",
        description: "Only used in studio, treated with love and care. Free shipping to CONUS.",
        price: 650.00,
        color: "Ferrari Red",
        condition: "Fair",
        location: "Chicago, IL",
        year_made: "2010s"
      },
      2: {
        id: 2,
        listerId: 6,
        makeId: 10,
        categoryId: 3,
        listingTitle: "Chise Blass Mooper",
        description: "Gigging pedal - no longer need and looking to sell. Serial Number #008",
        price: 450.00,
        color: "Original",
        condition: "Poor",
        location: "Chicago, IL",
        year_made: "2020"
      },
      3: {
        id: 3,
        listerId: 2,
        makeId: 3,
        categoryId: 2,
        listingTitle: "Peacewick Ferrari Standard Ash",
        description: "Got it for the girlfriend, but she's broken up with me. Don't need this anymore. 900 OBO.",
        price: 900.00,
        color: "Natural finish",
        condition: "Mint",
        location: "Scranton, PA",
        year_made: "2021"
      }
    },
    users: {
      4: {
        id: 4,
        username: "gm_Blue",
        email: "george_michael_bluth@imoscar.com"              
      },
      2: {
        id: 2,
        username: "bears_Beets_Battlestar",
        email: "dwightschrute@schrutefarms.org"
        }
    },
    shops: {
      3: {
        id: 3,
        owner_id: 4,
        shop_name: "Fakeblock",
        location: "Peoria, AZ"              
      },
      2: {
        id: 2,
        username: "bears_Beets_Battlestar",
        email: "dwightschrute@schrutefarms.org"
        }
    },
    reviews: {
      5: {
         id: 5, 
         reviewerId: 2,
         reviewedId: 3,
         rating: 3,
         body: "All good aside from there being a small nick on the guitar not shown in pics. Plays well and packed well."
        }
   },
   categories: {
     1: {
        id: 1,
        category: "Electric Guitar"
     },
     2: {
        id: 2,
        category: "Pedals and Effects"
     },
     3: {
        id: 3,
        category: "Basses"
     }
   },
   makes: {
     10: {
        id: 10,
        brand_name: "Chise Blass"
     },
     8: {
        id: 8,
        brand_name: "Schocter"
     },
     3: {
        id: 3,
        brand_name: "Peacewick"
     }
   }
 },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listingForm: ["Listing description cannot be blank"], ["Listing title cannot be blank"], ["Price cannot be blank"], ["Must pick a condition"], ["Must pick a category"]
  },
  session: { currentUserId: 4 }
}
```