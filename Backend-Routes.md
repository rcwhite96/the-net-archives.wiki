**/**
- GET - Brings the user to a splash page initially, and when logged in, brings to the home page with media.

**/login**
- GET - gets the form to log in
- POST - logs the user in

**/signup**
- GET - gets the form to sign up
- POST - signs the user up

**/:mediaId**
- GET - gets one piece of media

**/shelves**
- GET - gets all shelves
- POST - adds a shelf

**/shelves/:id**
- GET - get a single shelf
- PUT - edit a shelf
- DELETE - deletes a shelf

**/review/:id**
- GET - gets the reviews for a piece of media
- POST - add a review
- PUT - edit a review
- DELETE - delete a review