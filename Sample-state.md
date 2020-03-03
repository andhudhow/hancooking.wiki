```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "andhudhow",
        email: "andhudhow@gmail.com",
        firstName: "Andrew",
        lastName: "Howell",
        savedRecipeIds: [1,2],
        cookedRecipes: [1,2],
        groceryListRecipeIds: [1,2]
      },
      2: {
        id: 2,
        username: "alRomz",
        email: "alisoncooks@gmail.com",
        firstName: "Alison",
        lastName: "Roman"
        savedRecipeIds: [1,2]
        cookedRecipes: [2,3],
        groceryListRecipeIds: [3,4]
      }
		},
    recipes: {
      1: {
        id: 1,
        title: "Korean Fried Chicken",
        authorName: "Julia Moskin",
        serving: 4
        cookTime: 40,
        description: "Spicy Korean fried chicken, known as Yangnyeom Dak, became very popular in New York after                 
                      it was introduced around 2006. Cecilia Hae-Jin Lee, the author of “Quick and Easy Korean 
                      Cooking,” said fried chicken became popular in Korea when fast-food places opened there 
                      after the war.",
	ingredientIds: [1,2,3,4,5,6],
	preparationIds: [1,2,3,4,5],
        commentIds: [1,2,3],
        numRatings: 500,
        starRating: 4
      },
      2: {
        id: 2,
        title: "Korean Pancakes (Pa Jun)",
        authorName: "Leslie Kaufman",
        serving: 4,
        cookTime: 150,
        description: "As with most Korean recipes and dishes, you can tweak it to your own tastes—many people 
                     have their own delicious versions of pa jun. It's frankly difficult to make a bad batch of 
                     scallion pancakes. They work well with many different vegetables and even with different 
                     ratios of batter to scallions (in other words, more batter and fewer scallions, or less 
                     batter and more scallions and other vegetables)."
        ingredientIds: [7,8,9,10,11,12],
	preparationIds: [6,7,8],
        commentIds: [4,5,6,7],
        numRatings: 220,
        starRating: 5
      }
    },
    ingredients: {
      1: {
        id: 1,
        recipeId: 1,
        quantity: "1",
        description: "small yellow onion, coarsely grated",
        optional: false
      },
      2: {
        id: 2,
        recipeId: 1,
        quantity: "2",
        description: "cloves of garlic, minced",
        optional: false
      },
      3: {
        id: 3,
        recipeId: 1,
        quantity: "½",
        description: "teaspoon salt, plus more for coating",
        optional: false
      },
      4: {
        id: 4,
        recipeId: 1,
        quantity: "¼",
        description: "teaspoon black pepper, plus more for coating",
        optional: false
      },
      5: {
        id: 5,
        recipeId: 1,
        quantity: "8 to 10",
        description: "boneless, skinless chicken thighs, quartered, or 24 wings",
        optional: false
      },
      6: {
        id: 6,
        recipeId: 1,
        quantity: "2",
        description: "tablespoons toasted sesame seeds, more for garnish",
        optional: true
      }
    },
    preparations: {
      1: {
        id: 1,
        recipeId: 1,
        step: 1,
        description: "In a medium-size bowl, combine grated onion, garlic, salt and pepper. Add chicken and toss 
                     to coat well. Cover and set aside to marinate for about 1 hour."
      },
      2: {
        id: 2,
        recipeId: 1,
        step: 2,
        description: "In a large bowl, stir together chili paste, ketchup, sugar, sesame seeds and lemon juice.                      
                     Taste and adjust flavors to get a spicy-sweet-tangy finish. Set aside."
      },
      3: {
        id: 3,
        recipeId: 1,
        step: 3,
        description: "Pour oil into a large heavy pot to a depth of 1 1/2 inches. Heat to 350 degrees. Combine                      
                     flour and cornstarch in a shallow bowl and season with salt and pepper."
      },
      4: {
        id: 4,
        recipeId: 1,
        step: 4,
        description: "Working in batches to avoid crowding, lift chicken from marinade, dredge lightly in 
                     seasoned flour and cornstarch, gently drop into oil and fry for 5 to 7 minutes, turning 
                     occasionally, until golden brown and crisp. Drain on paper towels. Repeat with remaining 
                     chicken, checking oil temperature between batches."
      },
      5: {
        id: 5,
        recipeId: 1,
        step: 5,
        description: "For wings only, when all pieces are done, increase oil temperature to 375 degrees and 
                     refry in batches for 30 to 60 seconds, until very crisp. Drain once more on paper towels. 
                     While chicken is still hot, brush thickly with chili sauce. Serve hot, sprinkled with 
                     sesame seeds."
      }
    }
    ratings: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 1,
        starRating: 5
      },
      2: {
        id: 2,
        recipeId: 2,
        userId: 1,
        starRating: 2
      }
    },
    comments: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 1,
        body: "This was so good. I made for my dog (he eats human food) and he loved it!!!"
      },
      2: {
        id: 2,
        recipeId: 1,
        userId: 2,
        body: "I don't mean to be rude, but this has too much chili oil."
      }
    },
    savedRecipes: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 1
      },
      2: {
        id: 2,
        recipeId: 2,
        userId: 1
      },
      3: {
        id: 3,
        recipeId: 4,
        userId: 1
      }
    },
    markedCooked: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 1
      },
      2: {
        id: 2,
        recipeId: 2,
        userId: 1
      },
      3: {
        id: 3,
        recipeId: 4,
        userId: 1
      }
    }
  },
  ui: {
    loading: true
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
