# Template Routes

    1. Home Page
        /home
    2. Dashboard
        /dashboard
    3. Recipe Library
        /recipe-library
    4. Cookbook page
    5. Recipe

# Form Routes

    1. User Signup
        /signup
    2. User Login
        /login
    3. Review Form
        lives on the recipe page

# API Routes

    1. Cooked status (marking the recipe as cooked)
        put request
        /api/cookbooks/:cookbookid/recipies/:recipiesid/
    2. Write a review (writting a new review)
        post request
        /api/recipes/:recipesid/reviews
