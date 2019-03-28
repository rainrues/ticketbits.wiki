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
            startDate: "4/6/2019"
            endDate: "4/7/2019"
            startTime: "10:00pm"
            endTime: "4:00am"
            age: 21
            lowPrice: 5
            highPrice: 20
            location: "Founders Lab, NYC"
            about: "A night to celebrate, dance, and bring in the new year"
            numTickets: 100
            imageUrl: "party_pic.jpg"
            authorIds: [1]
            attendingUserIds: [3, 7, 23, 5646, 324, 33, 12]
            likerIds: [4, 5, 6, 234]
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