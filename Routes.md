# Frontend Routes
* `/` - home page
* `/login` 
* `/signup`
* `/discover` - listings index page
* `/listings/:listingId` - listings show page with reviews
* `users/:userId` - user profile page

# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users - sign up
* GET /api/users/:id - profile page
### session
* POST /api/session - log in
* DELETE /api/session - log out
### listings
* GET /api/listings - returns listings based on search (using params)
* GET /api/listings/:id - returns single listing
* POST /api/listings - create listing
* PATCH /api/listings/:id - edits listing
* DELETE /api/listings/:id - deletes listing
### bookings
* POST /api/listings/:listing_id/bookings - creates booking for a listing
* DELETE /api/bookings/:listing_id - deletes booking
### reviews
* POST /api/listings/:listing_id/reviews - creates new review for a listing
* PATCH /api/reviews/:id - edits review
* DELETE /api/reviews/:id - deletes review