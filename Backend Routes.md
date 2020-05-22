# Backend Routes

## HTML

- `GET /` - Root page

---

## API Endpoints

### users

- `GET /api/users` - returns user information for displayed products, comments, etc.
- `GET /api/users/:id` - returns user information for user profile, etc.
- `GET /api/users/current` - returns current signed in user
- `POST /api/users/register` - signs up a new user
- `POST /api/users/login` - logs in a user
- `PUT /api/users/:id` - edit user information
- `DELETE /api/users/:id` - delete user profile

### sellers

- `GET /api/sellers` - returns seller information for all sellers
- `GET /api/sellers/:id` - returns seller information for seller profile, etc.
- `POST /api/sellers` - signs up a new seller
- `PUT /api/sellers/:id` - edit seller information
- `PUT /api/sellers/:id/resign` - resigns current user from seller administration
- `DELETE /api/sellers/:id` - delete seller profile

### releases

- `GET /api/releases` - returns collection of releases, filtered by `data` and/or `params`
- `GET /api/releases/:id` - returns release information
- `GET /api/releases/personnel/:personnel_id` - returns all releases featuring a single personnel record
- `POST /api/releases` - creates a new release
- `PUT /api/releases/:id` - edit release
- `DELETE /api/releases/:id` - delete release

### tracks

- `GET /api/tracks` - returns collection of tracks, filtered by `data` and/or `params`
- `GET /api/tracks/:id` - returns track information
- `GET /api/tracks/personnel/:personnel_id` - returns all tracks by personnel
- `GET /api/tracks/release/:release_id` - returns all tracks by release
- `POST /api/tracks` - creates a new track
- `PUT /api/tracks/:id` - edit track
- `DELETE /api/tracks/:id` - delete track

### products

- `GET /api/products` - returns collection of products, filtered by `data` and/or `params`
- `GET /api/products/:id` - returns product information
- `GET /api/products/seller/:seller_id` - returns all products from a seller
- `POST /api/products` - creates a new product
- `PUT /api/products/:id` - edit product
- `DELETE /api/products/:id` - delete product

### personnel

- `GET /api/personnel` - returns collection of personnel, filtered by `data` and/or `params`
- `GET /api/personnel/:id` - returns personnel information
- `GET /api/personnel/release/:release_id` - returns all personnel from a release
- `POST /api/personnel` - creates a new personnel
- `PUT /api/personnel/:id` - edit personnel
- `DELETE /api/personnel/:id` - delete personnel

### comments

- `GET /api/comments/all` - Admin Only: returns comments filtered by `data` and/or `params`
- `GET /api/comments/:id` - returns comment
- `GET /api/comments/:resource/:resource_id` - returns all comments for a resource
- `POST /api/comments` - creates a new comment
- `PUT /api/comments/:id` - edit comment
- `PUT /api/comments/:id/like` - like or unlike comment
- `DELETE /api/comments/:id` - delete comment

### reviews

- `GET /api/reviews/all` - Admin Only: returns reviews filtered by `data` and/or `params`
- `GET /api/reviews/:id` - returns review
- `GET /api/reviews/:resource/:resource_id` - returns all reviews for a resource
- `POST /api/reviews` - creates a new review
- `PUT /api/reviews/:id` - edit review
- `PUT /api/reviews/:id/like` - like/unlike a review
- `DELETE /api/reviews/:id` - delete review
