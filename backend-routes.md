# Backend Routes
## HTML 
 + **GET /StaticPagesController#root**
## API Endpoints
### Users
 + **GET /api/users** - returns the user information of displayed event and for the User Search feature
 + **POST /api/users** - sign up
### Session
 + **POST /api/session** - log in
 + **DELETE /api/session** - log out
### Tickets
 + **GET /api/tickets** - returns relevant tickets (filtered by user or event)
 + **POST /api/tickets** - buy a ticket
 + **PATCH /api/tickets/:id** - edit ticket info
### Events
 + **GET /api/events** - returns relevant events (filtered by data/params)
 + **GET /api/events/:id** - returns specific event info
 + **POST /api/events** - create an event
 + **PATCH /api/events/:id** - edit event info
 + **DELETE /api/events/:id** - delete an event
### Likes
 + **POST /api/events/likes** - like an event
 + **PATCH /api/events/likes/:id** - unlike an event
### Follows
 + **POST /api/users/follows** - follow a user
 + **PATCH /api/users/follows/:id** - unfollow or block a user