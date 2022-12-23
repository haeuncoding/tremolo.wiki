## HTML

---

* `GET /` - `StaticPagesController#root`

---

## API Endpoints

---

`users`
> * `GET /api/users` - returns user information of their listings (if any) and for the User Search feature.
> * `POST /api/users` - sign up.

`session`
> * `GET /api/session` - restore session.
> * `POST /api/session` - log in.
> * `DELETE /api/session` - log out.

`listings`
> * `GET /api/listings` - returns relevant listings (filtered by `data`/`params`, and also by `make` and `category`).
> * `GET /api/:user_id/listings` - returns listings from one shop.
> * `GET /api/listings/:id` - returns specific listing.
> * `POST /api/listings` - creates a listing.
> * `PATCH /api/listings/:id` - edits a listing.  
> * `DELETE /api/listings/:id` - removes a listing.

`shops`
> * `GET /api/users/:shop_id` - returns a shop and its listings.
> * `DELETE /api/users/:shop_id` - deletes a shop and its listings.

`shop_reviews`
> * `POST /api/shop_reviews` - creates a review.
> * `PATCH /api/shop_reviews/:id` - edits a review.  
> * `DELETE /api/shop_reviews/:id` - removes a review.

`listing_reviews`
> * `POST /api/listing_reviews` - creates a review.
> * `PATCH /api/listing_reviews/:id` - edits a review.  
> * `DELETE /api/listing_reviews/:id` - removes a review.

`categories`
> * `GET /api/categories/:id` - gets a category and its various listings.  

`makes`
> * `GET /api/categories/:id` - gets a make and its various listings.  
