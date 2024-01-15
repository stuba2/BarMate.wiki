## User Authentication/Authorization
* Creates a new user, logs them in as the current user, and returns the current user's information
  * `POST /api/users`
* Logs in an existing user with valid credentials and returns the current user's information
  * `POST /api/session`
* Returns the information about the current user that is logged in
  * `GET /api/session`

## Recipes
* Returns all the recipes
  * `GET /api/recipes`
* Returns the details of a recipe specified by its id
  * `GET /api/recipes/:recipe_id`
* Returns all recipes created by the current user
  * `GET /api/recipes/user`
* Creates and returns the details of a new recipe
  * `POST /api/recipes`
* Creates and returns a new image for a recipe specified by its id
  * `POST /api/recipes/:recipe_id/image`
* Updates and returns an existing recipe
  * `PUT /api/recipes/:recipe_id`
* Deletes an existing recipe
  * `DELETE /api/recipes/:recipe_id`
* Deletes an image on an existing recipe
  * `DELETE /api/recipes/:recipe_id/image/:image_id`


# Ingredients
* Returns all the ingredients
  * `GET /api/ingredients`
* Returns the details of an ingredient specified by its id
  * `GET /api/ingredients/:ingredient_id`
* Creates and returns the details of a new ingredient
  * `POST /api/ingredients`
* Creates and returns a new image for a ingredient specified by its id
  * `POST /api/ingredients/:ingredient_id/image`

# Bars
* Returns the details of the current user's bar
  * `GET /api/bars/user`
* Creates and returns the details of the current user's bar
  * `POST /api/bars/user`
* Updates and returns the details of the current user's bar
  * `PUT /api/bars/user`

# Reviews
* Returns all the reviews written by the current user
  * `GET /api/reviews/user`
* Returns all the reviews that belong to a recipe specified by id
  * `GET /api/recipes/:recipe_id/reviews`
* Creates and returns a new review for a recipe specified by id
  * `POST /api/recipes/:recipe_id/reviews`
* Updates and returns an existing review
  * `PUT /api/recipes/:recipe_id/reviews/:review_id`
* Deletes an existing review
  * `DELETE /api/recipes/:recipe_id/reviews/:review_id`

# Toasts
* Returns all toasts that belong to a recipe specified by id
  * `GET /api/recipes/:recipe_id/toasts`
* Creates and returns details of a toast on a recipe specified by id
  * `POST /api/recipes/:recipe_id/toasts`
* Removes a toast from an existing recipe
  * `DELETE /api/recipes/:recipe_id/toasts`

