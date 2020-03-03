`users`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `email` | string | not null, indexed, unique |
|  `first_name` | string | not null |
|  `last_name` | string | not null |
|  `password_digest` | string | not null |
|  `session_token` | string | not null, indexed, unique |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `email, unique: true`


***
`recipes`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `title` | string | not null |
|  `author_name` | string | not null |
|  `servings` | integer | not null |
|  `min_duration` | integer | not null |
|  `description` | string | not null |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

***
`ingredients`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `recipe_id` | integer | not null, foreign_key, indexed |
|  `quantity` | string | not null |
|  `description` | string | not null |
|  `optional` | boolean | not null |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `recipe_id`<br /> 
`recipe_id` references `recipes`

***
`prep_steps`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `recipe_id` | integer | not null, foreign_key, indexed |
|  `step` | integer | not null |
|  `description` | string | not null |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `recipe_id` <br />
`recipe_id` references `recipes`


***
`ratings`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `recipe_id` | integer | not null, foreign_key, indexed |
|  `user_id` | integer | not null, foreign_key, indexed |
|  `star_rating` | integer | not null |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |


index on `recipe_id`
`recipe_id` references `recipes`
`user_id` references `users`


***
`comments`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `recipe_id` | integer | not null, foreign_key, indexed |
|  `user_id` | integer | not null, foreign_key |
|  `body` | description | not null |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `recipe_id`
`recipe_id` references `recipes` <br />
`user_id` references `users`

***
`saved_recipes`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `user_id` | integer | not null, foreign_key, indexed |
|  `recipe_id` | integer | not null, foreign_key |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `user_id`
`user_id` references `users` <br />
`recipe_id` references `recipes`

***
`grocery_list_recipes`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `user_id` | integer | not null, foreign_key, indexed |
|  `recipe_id` | integer | not null, foreign_key, |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `user_id`
`user_id` references `users` <br />
`recipe_id` references `recipes`

***
`cooked_recipes`
|  **column name** | **data type** | **details** |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `user_id` | integer | not null, foreign_key, indexed |
|  `recipe_id` | integer | not null, foreign_key |
|  `created_at` | datetime | not null |
|  `updated_at` | datetime | not null |

index on `user_id`
`user_id` references `users` <br />
`recipe_id` references `recipes`
