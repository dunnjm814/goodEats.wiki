# Template Routes

    1. Home Page
        /splash
    2. Dashboard
        /dashboard/:userid
    3. Cookbook page
        /user/cookbooks/:cookbookid
    4. Recipe
        /recipe/:id

# Form Routes

    1. User Signup
        /users/signup
    2. User Login
        /users/login
    3. Review Form
        lives on the recipe page


# API Routes

    1. Cooked status (marking the recipe as cooked)
        put request
        /api/cookbooks/:cookbookid/recipies/:recipiesid/
    2. Write a review (writting a new review)
        post request
        /api/recipes/:id
    3. Add recipe to cookbook
       post request
       /api/cookbook/:cookbookdid/recipes/:recipeid


