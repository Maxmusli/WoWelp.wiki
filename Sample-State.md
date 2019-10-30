``` JavaScript
{
  entities: {
    users: {
      1: {
        id: 1,
        fname: "Michael",
        lname: "Scott",
        email: "michaelscott@dundermifflin.com",
        zipcode: 18510,
        reviewIds: [1, 2]
      },
      2: {
        id: 2,
        fname: "Dwight",
        lname: "Schrute",
        email: "dwightkschrute@dundermifflin.com",
        zipcode: 18510,
        reviewIds: [1, 2, 3]
      }
    },
    businesses: {
      1: {
        id: 1,
        name: "Backyard Ale House",
        address: "523 Linden St",
        city: "Scranton",
        state: "PA",
        zipcode: 18503,
        category: "Bars",
        subCategory: "American",
        description: "Michael Scott's favorite place on Friday night",
        businessHour: "11:00 am - 2:00 am",
        latitude:,
        longitude:,
        phoneNumber: "(570)955-0192",
        parking: "Yes",
        Delivery: "Yes",
        reservation: "No",
        priceRange: "$$"
      },
      2: {
        id: 2,
        name: "Cor Bar & Restaurant",
        address: "463 Madison St",
        city: "Wilkes Barre",
        state:  "PA",
        zipcode: 18705,
        category: "Italian",
        subCategory: "Seafood",
        description: "Michael Scott's favorite place on Saturday night",
        businessHour: "4:00 pm - 10:00 pm",
        latitude:,
        longitude:,
        phoneNumber: "(570)270-3818",
        parking: "Yes",
        Delivery: "No",
        reservation: "Yes",
        priceRange: "$$"
      },
      3: {
        id: 3,
        name: "The Garden A Mediterranean Restaurant",
        address: "116 N Washington Ave",
        city: "Scranton",
        state: "PA",
        zipcode: 18503,
        category: "Lebanese",
        subCategory: "Mediterranean",
        description: "Dwight hates this place",
        businessHour: "11:00 am - 9:00 pm",
        latitude:
        longitude:
        phoneNumber: "(570)299-1723",
        parking: "Yes",
        Delivery: "No",
        reservation: "Yes",
        priceRange: "$$$"
      },
    },
    reviews: {
      1: {
        id: 1,
        author_id: 1,
        business_id: 1,
        body: "I come here every friday night and this is where I host the Dundies every year."
        rating: 4.5
      },
      2: {
        id: 2,
        author_id: 1,
        business_id: 2,
        body: "I liked this place until a waiter (HIS NAME IS JIM) stole my joke"
        rating: 2.0
      },
      3: {
        id: 3
        author_id: 2
        business_id: 1
        body: "I only come to this place with Michael. And I give a 4 star because of Michael."
        rating: 4.0
      },
      4: {
        id: 4,
        author_id: 2,
        business_id: 2,
        body: "Worst restaurant in town. Their hotdog is the worst."
        rating: 1.0
      },
      5: {
        id: 5,
        author_id: 2
        business_id: 3
        body: "Not bad. I wish they could use ingrediants from the Schrute Farm."
        rating: 3.0
      }
    }
  }
}