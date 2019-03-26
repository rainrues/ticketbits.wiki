Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* **/**
  * Main
* **/login**
  * SessionForm
* **/signup**
  * SessionForm
* **/browse**
  * EventIndex
  * EventIndexItem
  * SearchComponent
* **/users/:userId**
  * CreatedEventIndex
  * CreatedEventIndexItem
* **/users/:userId/likedEvents**
  * LikedEventIndex
  * LikedEventIndexItem
* **/events/new**
  * EventForm
* **/events/:eventId**
  * EventShow
* **/events/:eventId/edit**
  * EditEventForm