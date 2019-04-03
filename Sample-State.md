```Javascript
{
   entities: {
      users: {
          1: {
             id: 1
             firstName: "Rain",
             lastName: "Rues",
             username: "wholegrainboy",
             producer_name: "Prism Events",
             ticketIds: [1, 11, 36, 112],
             createdEventIds: [7, 9],
             likedEventIds: [8, 14, 36, 99],
             followedUserIds: [3, 6, 8]
             image_url: "profpic.jpg"
             location_id: 33
             }
      }
      events: {
         1: {
            id: 1 
            title: "birthday dance party"
            start_date: "April 6 2019"
            end_date: "April 7 2019"
            start_time: "22:00"
            end_time: "4:00"
            age: 21
            low_price: 5
            price: 20
            venue_name: "Founders Lab, NYC"
            address: "28 Montrose st"
            address2: ""
            city: "Brooklyn"
            state: "New York"
            country: "United States of America"
            zip: 11116
            about: "A night to celebrate, dance, and bring in my new year"
            num_tickets: 100
            image_url: "party_pic.jpg"
            user_id: [1]
            attending_user_ids: [3, 7, 23, 5646, 324, 33, 12]
            liker_ids: [4, 5, 6, 234]
            }
      }  
   tickets: {

   }
   ui: {
      loading: true/false
      modal: "I'm not sure what should go here?"
   },
   errors: {
      login: ["Incorrect username or password"],
      ticketCreation: ["Please fill in all required fields"]
      ticketPurchase: ["Please fill in all required fields"]
   },
   session: { currentUserId: 1 }
}
```