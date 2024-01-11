
![schema v2](https://github.com/stuba2/BarMate/assets/81718345/f74c8470-be41-4780-81d2-39d90ae56a4e)

# users

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| username | string(64) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword | string(255) | not null |
| dob | timestamp | not null |
| barId | int | not null |

* `barId` references `barIngredients` table

# recipes

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null, unique |
| description | text(1000) | |
| instructions | text(2000) | not null |
| userId | int | not null |

* `userId` references `users` table

# ingredients

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null, unique |

# reviews 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| reviewText | string(1000) | not null |
| rating | int | not null |
| userId | int | not null |
| recipeId | int | not null |

* `userId` references `users` table
* `recipeId` references `recipes` table

# toasts

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| userId | int | not null |
| recipeId | int | not null |

* `userId` references `users` table
* `recipeId` references `recipes` table

# barIngredients 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| ingredientId | int | not null |
| userId | int | not null |

* `ingredientId` references `ingredients` table
* `userId` references `users` table

# recipeIngredients 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| amount | decimal(4,2) | not null |
| unit | enum | not null |
| recipeId | int | not null |
| ingredientId | int | not null |

* `recipeId` references `recipes` table
* `ingredientId` references `ingredients` table

# recipeImages 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| recipeId | int | not null |
| url | string(255) | not null |

* `recipeId` references `recipes` table

# ingredientImages

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| ingredientId | int | not null |
| url | string(255) | not null |

* `ingredientId` references `ingredients` table