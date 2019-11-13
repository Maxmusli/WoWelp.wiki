# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * (main component goes here)

The following routes, defined in `App`, will render main components

* `/`
  * `Home`
* `/signup`
  * `SignupForm`
* `/login`
  * `LoginForm`
* `/search`
  * `BusinessIndex`
* `/search/:businessId`
  * `BusinessShow`
* `/search/:businessId/review`
  * `ReviewForm`