```Javascript
{
   entities: {
      users: {
         id: {
            id: integer
            firstName: string
            lastName: string
            ticketIds: array of integers
            createdEventIds: array of integers
            likedEventIds: array of integers
            followedUserIds: array of integers
         }
      }
      events: {
         id: {
            id: integer 
            title: string
            startDate: integer
            endDate: integer
            startTime: integer
            endTime: integer
            age: integer
            lowPrice: integer
            highPrice: integer
            location: string
            about: text
            numTickets: integer
            imageUrl: string
            authorIds: array of integers
            attendingUserIds: array of integers
            interestedUserIds: array of integers
         }
      }  
   }
   ui: {
      loading: true/false
   },
   errors: {
      login: ["Incorrect username or password"],
      ticketCreation: ["Please fill in all required fields"]
      ticketPurchase: ["Please fill in all required fields"]
   },
   session: { currentUserId: integer }
}
```