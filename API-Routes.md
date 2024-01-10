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
  * `GET /api/recipes/:recipeId`
* Returns all recipes created by the current user
  * `GET /api/recipes/user`
* Creates and returns the details of a new recipe
  * `POST /api/recipes`
* Creates and returns a new image for a recipe specified by its id
  * `POST /api/recipes/:recipeId/image`
* Updates and returns an existing recipe
  * `PUT /api/recipes/:recipeId`
* Deletes an existing recipe
  * `DELETE /api/recipes/:recipeId`
* Deletes an image on an existing recipe
  * `DELETE /api/recipes/:recipeId/image/:imageId


# Ingredients
* Returns all the ingredients
  * `GET /api/ingredients`
* Returns the details of an ingredient specified by its id
  * `GET /api/ingredients/:ingredientId`
* Creates and returns the details of a new ingredient
  * `POST /api/ingredients`
* Creates and returns a new image for a ingredient specified by its id
  * `POST /api/ingredients/:ingredientId/image`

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
  * `GET /api/recipes/:recipeId/reviews`
* Creates and returns a new review for a recipe specified by id
  * `POST /api/recipes/:recipeId/reviews`
* Updates and returns an existing review
  * `PUT /api/recipes/:recipeId/reviews/:reviewId`
* Deletes an existing review
  * `DELETE /api/recipes/:recipeId/reviews/:reviewId`

# Toasts
* Returns all toasts that belong to a recipe specified by id
  * `GET /api/recipes/:recipeId/toasts`
* Creates and returns details of a toast on a recipe specified by id
  * `POST /api/recipes/:recipeId/toasts`
* Removes a toast from an existing recipe
  * `DELETE /api/recipes/:recipeId/toasts`

