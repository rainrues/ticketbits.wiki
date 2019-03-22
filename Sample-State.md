```Javascript
{
   entities: {
      users: {
         id: {
            id: integer
            firstName: string
            lastName: string
            ticketIds: array_of_integers
            createdEventIds: array_of_integers
            likedEventIds: array_of_integers
            followedUserIds: array_of_integers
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
            authorIds: array_of_integers
            attendingUserIds: array_of_integers
            interestedUserIds: array_of_integers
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