# **Backend Routes**

## **HTML**

- `GET /` `StaticPagesController#root`

## **API Endpoints**

### **`users`**

- `POST /api/users` - sign up
- `GET /api/user/:id` - returns individual user (includes `saved recipes`, `cooked recipes`, `grocery list recipes`)

### **`session`**

- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `recipes`

- `GET /api/recipes` - returns relevant recipes (includes `ingredients`, `preparation`, `ratings`)
- `GET /api/recipes/:id` - returns individual recipe (includes `comments`, `ingredients`, `preparation` )

### **`saved recipes` - for recipe box**

- `POST /api/saved_recipes/` - post a comment
- `DELETE /api/saved_recipes/:id` - delete a comment

### **`ratings`**

- `POST /api/recipes/:id/ratings` - rate a recipe
- `PATCH /api/ratings/:id` - update a rating
- `DELETE /api/ratings/:id` - delete a rating

### **`comments`**

- `POST /api/recipes/:id/comment/` - post a comment on recipe
- `DELETE /api/comments/:id` - delete a comment

### **`cooked recipes` - for recipes marked as 'cooked'**

- `POST /api/saved_recipes/` - post a comment
- `DELETE /api/saved_recipes/:id` - delete a comment

### **`grocery list recipes` - for recipes added to 'grocery list'**

- `POST /api/grocery_list_recipes/` - add a recipe to grocery list
- `DELETE /api/grocery_list_recipes/:id` - delete a recipe from grocery list