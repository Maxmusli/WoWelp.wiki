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

* `GET` `/api/chirps` - returns relevant businesses (filtered by categories/subcategories/zipcode)
* `GET` `/api/chirps/:id` - returns business page 
* `POST` `/api/chirps` - creates a business page
* `PATCH` `/api/chirps/:id` - edit a business page
* `DELETE` `/api/chirps/:id` - remove a business page

## `reviews`