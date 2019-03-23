# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### listings
* GET /api/listings - returns listings based on search (using params)
* GET /api/listings/:id - returns listing
### bookings
* POST /api/listings/:listing_id/bookings - creates booking for a listing
* DELETE /api/bookings/:listing_id - deletes booking
### reviews
* POST /api/listings/:listing_id/reviews - creates new review for a listing
* PATCH /api/reviews/:id - edits review
* DELETE /api/reviews/:id - deletes review