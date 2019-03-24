# Backend Routes
## HTML 
 + **GET /StaticPagesController#root**
## API Endpoints
### Users
 + **GET /api/users** - returns the user information of displayed event and for the User Search feature
 + **POST /api/users** - sign up
 + **PATCH /api/users/:id** - edit user info
 + **DELETE /api/users/:id** - delete user
### Session
 + **POST /api/session** - log in
 + **DELETE /api/session** - log out
### Tickets
 + **GET /api/tickets** - returns relevant tickets (filtered by data/params)
 + **GET /api/tickets/:id** - returns specific ticket info
 + **POST /api/tickets** - buy a ticket
 + **PATCH /api/tickets/:id** - edit ticket info
### Events
 + **GET /api/events** - returns relevant events (filtered by data/params)
 + **GET /api/events/:id** - returns specific event info
 + **POST /api/events** - create an event
 + **PATCH /api/events/:id** - edit event info
 + **DELETE /api/events/:id** - delete an event
### Likes
 + **GET /api/events/likes** - returns relevant likes count (filtered by data/params)
 + **POST /api/events/likes** - like an event
 + **PATCH /api/events/likes/:id** - unlike an event
### Follows
 + **GET /api/users/follows** - returns relevant follow information (filtered by data/params)
 + **GET /api/users/follows/:id** - returns specific follow info
 + **POST /api/users/follows** - follow a user
 + **PATCH /api/users/follows/:id** - unfollow or block a user