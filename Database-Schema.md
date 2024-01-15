
![schema v2](https://github.com/stuba2/BarMate/assets/81718345/f74c8470-be41-4780-81d2-39d90ae56a4e)

# users

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| username | string(64) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword | string(255) | not null |
| dob | timestamp | not null |
| bar_id | int | not null |

* `bar_id` references `bar ingredients` table

# recipes

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null, unique |
| description | text(1000) | |
| instructions | text(2000) | not null |
| user_id | int | not null |

* `user_id` references `users` table

# ingredients

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null, unique |

# reviews 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| review_text | string(1000) | not null |
| rating | int | not null |
| user_id | int | not null |
| recipe_id | int | not null |

* `user_id` references `users` table
* `recipe_id` references `recipes` table

# toasts

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| user_id | int | not null |
| recipe_id | int | not null |

* `user_id` references `users` table
* `recipe_id` references `recipes` table

# bar ingredients 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| ingredient_id | int | not null |
| user_id | int | not null |

* `ingredient_id` references `ingredients` table
* `user_id` references `users` table

# recipe ingredients 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| amount | decimal(4,2) | not null |
| unit | enum | not null |
| recipe_id | int | not null |
| ingredient_id | int | not null |

* `recipeId` references `recipes` table
* `ingredient_id` references `ingredients` table

# recipe images 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| recipe_id | int | not null |
| url | string(255) | not null |

* `recipe_id` references `recipes` table

# ingredient images

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| ingredient_id | int | not null |
| url | string(255) | not null |

* `ingredientId` references `ingredients` table