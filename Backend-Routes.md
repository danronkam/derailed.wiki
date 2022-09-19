# Backend Routes
* GET / - StaticPagesController#root

# API Endpoints

## users
* GET /api/users/:id - users show page
* POST /api/users - create user
* PATCH /api/users/:id - edit user information
* DELETE /api/users/:id - delete user information

## session
* POST /api/session -log in
* DELETE /api/session - log out

## listings
* GET /api/listings - returns all listings
* GET /api/listings/:id - return a listing
* GET /api/listings/:user_id- returns all listings for user 
* POST /api/listings - creates a listing
* PATCH /api/listings/:id - edit a listing
* DELETE /api/listings/:id - remove a listing

## Comments
* POST /api/comments-create comments
* PATCH /api/comments/:id - edit comments
* GET /api/comments/:author_id- all comment of a user
* DELETE /api/comments/:id - delete comments information

