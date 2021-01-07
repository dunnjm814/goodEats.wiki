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
        /recipe/:id

<!--  preferences as a bonus -->

# Form Routes

    1. User Signup
        /signup
    2. User Login
        /login
    3. Review Form
        lives on the recipe page
<!-- search is a form but lives in the nav bar, can be redirected to a search page -->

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


