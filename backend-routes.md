# Backend Routes

## HTML

* `GET/` `StaticPagesController#root`

## API Endpoints

## `users`

* `GET` `/api/users` - returns the user information with matching id
* `POST` `/api/users` - sign up

## `session`

* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

## `businesses`

* `GET` `/api/businesses` - returns relevant businesses (filtered by categories/subcategories/zipcode)
* `GET` `/api/businesses/:id` - returns business page 
* `POST` `/api/businesses` - creates a business page
* `PATCH` `/api/businesses/:id` - edit a business page
* `DELETE` `/api/businesses/:id` - remove a business page

## `reviews`

* `POST` `/api/businesses/:business_id/reviewes` - post a review on business page
* `DELETE` `/api/businesses/:business_id/reviewes` - delete a review on business page