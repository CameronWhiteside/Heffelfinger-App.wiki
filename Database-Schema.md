# **Database Schema**
Visual Available [Here]


## `Users`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userName      | string(50)| not null, unique               |
| hashedPassword| string    | not null                       |
| email         | string    | not null, unique               |

## `UserRoles`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| userId        | integer   | not null, unique               |
| roleId        | integer   | not null                       |

* userId references `Users` table
* roleId references `SiteRoles` table


## `SiteRoles`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| role       | string    | not null, unique          |


## `images`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| url         | string    | not null              |


## `tagcategories`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null, unique      |


## `tags`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| tagCategoryId | integer   | not null                       |

* tagCategoryId references `tagcategories` table

## `statustypes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| type          | string    | not null, unique               |


## `ingredients`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |


## `measurements`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| type          | string    | not null, unique               |



* imageId references `images` table

## `collections`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| userId        | integer   | not null                       |

* userId references `users` table

## `recipes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null                       |
| description   | text      | not null                       |
| userId        | integer   | not null                       |
| steps         | text      | not null                       |
| imageId       | integer   |                                |

* userId references `users` table
* imageId references `images` table

## `recipecollections`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| recipeId      | integer   | not null                       |
| collectionId  | integer   | not null                       |

* recipeId references `recipes` table
* collectionId references `collections` table

## `reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null                       |
| recipeId      | integer   | not null                       |
| review        | string    | not null                       |
| imageId       | integer   |                                |
| rating        | integer   | not null                       |

* userId references `users` table
* recipeId references `recipes` table
* imageId references `images` table

## `recipetags`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| tagId         | integer   | not null                       |
| recipeId      | integer   | not null                       |

* tagId references `tags` table

## `recipestatuses`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| userId        | integer   | not null                       |
| recipeId      | integer   | not null                       |
| statusId      | integer   | not null                       |

* userId references `users` table
* recipeId references `recipes` table
* statusId references `statuses` table

## `recipeingredients`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| recipeId      | integer   | not null                       |
| ingredientId  | integer   | not null                       |
| quantity      | numeric   | not null                       |
| measurementId | integer   | not null                       |

* recipeId references `recipes` table
* ingredientId references `ingredients` table
* measurementId references `measurements` table

[Here]: https://dbdiagram.io/d/61d636673205b45b73d8c2a2