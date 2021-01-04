# Template Routes

    1. Home Page
        /home
    2. Dashboard
        /dashboard/:userid
    3. Recipe Library
        /recipe-library
    4. Cookbook page
        /user/cookbooks/:cookbookid
    5. Recipe
        /recipe/:title
    6. Preferences
<!-- ask about /:tile or /:recipeid for this template and for writing a review api route, ask about preferences and wether our not we need database schema and or what the preferences page should look like -->

# Form Routes

    1. User Signup
        /signup
    2. User Login
        /login
    3. Review Form
        lives on the recipe page
<!-- preferences as a form? search as a form? ask JM -->

# API Routes

    1. Cooked status (marking the recipe as cooked)
        put request
        /api/cookbooks/:cookbookid/recipies/:recipiesid/
    2. Write a review (writting a new review)
        post request
        /api/recipes/:title
