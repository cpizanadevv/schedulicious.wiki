# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid-out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.
## Log In
* As a registered user, I want to be able to log in to the website via a log-in form.

    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid-out form.
        * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality.
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.

    * When I'm on either the `/signup` or `/login` pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.

    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying recent recipes.
            * So that I can easily log out to keep my information secure.
# Recipes
## Create Recipes
* As a logged-in user, I want to be able to create new recipes.

    * When I'm on the /new-recipe page:
        * I can write and submit a new recipe, including ingredients and instructions.
        * I can upload images for the recipe.
        * I can categorize the recipe.
            * So that I can share my cooking ideas with others.
## View Recipes
* As a logged-in or logged-out user, I want to view recipes.

    * When I'm on the /recipes page:
        * I can view a selection of recipes including those that I have created or those created by other users.
        * I can see recipe details, including ingredients, instructions, and images.
            * So that I can find and explore different recipes.
## Edit Recipes
* As a logged-in user, I want to be able to edit my recipes.

    * When I'm on the /recipes/ page:
        * I can click "Edit" to make changes to my recipes.
            * So that I can update any errors or make improvements to my recipes.
## Delete Recipes
* As a logged-in user, I want to be able to delete my recipes.

    * When I'm on the /recipes/ page:
        * I can click "Delete" to permanently remove a recipe I have posted.
            * So that I can remove recipes that I no longer wish to keep.

# Schedule
## View Schedule
* As a logged-in user, I want to view my meal schedule.

    * When I'm on the /schedule page:
        * I can see my planned meals for the week.
            * So that I can manage my meal planning effectively.
## Add to Schedule
* As a logged-in user, I want to add meals or recipes to my schedule.

    * When I'm on the /schedule page:
        * I can select meals or recipes and add them to specific dates.
            * So that I can plan my meals in advance.
## Edit Schedule
* As a logged-in user, I want to edit my meal schedule.

    * When I'm on the /schedule page:
        * I can update or rearrange scheduled meals.
            * So that I can adjust my meal plans as needed.
## Remove from Schedule
* As a logged-in user, I want to remove meals from my schedule.

    * When I'm on the /schedule page:
        * I can delete scheduled meals.
            * So that I can modify my meal plans.
# Ingredients
## Add Ingredients
* As a logged-in user, I want to add ingredients to my recipes.

    * hen I'm on the /new-recipe or /recipes/
page:
        * I can input and list ingredients for my recipes.
            * So that my recipes are complete and accurate.
# Grocery Lists
## View Grocery List
* As a logged-in user, I want to view my grocery list.

    * When I'm on the /grocery-list page:
        * I can see all items on my grocery list.
            * So that I can keep track of what I need to buy.
## Edit Grocery List
* As a logged-in user, I want to edit my grocery list.

    * When I'm on the /grocery-list page:
        * I can add, modify, or remove items from the list.
        * The items will appear categorized.
            * So that my grocery list remains current and organized.
## Search Ingredients
* As a logged-in user, I want to search for ingredients and use auto-complete.

    * When I'm adding ingredients to a recipe:
        * I can search for and select ingredients from a database.
            * So that adding ingredients is quick and accurate.
# Tags
## Tag Recipes
* As a logged-in user, I want to tag my recipes with relevant keywords.

    * When I'm creating or editing a recipe:
        * I can add tags to categorize my recipes.
            * So that they are easier to search and organize.
## Filter by Tags
* As a logged-in user, I want to filter recipes by tags.

    * When I'm on the /recipes or search page:
        * I can select tags to filter the list of recipes.
            * So that I can find recipes that match specific criteria.
# Favorites
## Add to Favorites
* As a logged-in user, I want to add recipes to my favorites.

    * When I'm viewing a recipe:
        * I can click "Add to Favorites."
            * So that I can quickly access recipes I like.
## Remove from Favorites
* As a logged-in user, I want to remove recipes from my favorites.

    * When I'm viewing my favorites list:
        * I can click "Remove" to delete recipes from my favorites.
            * So that my favorites list stays current.
## View Favorites
* As a logged-in user, I want to view my favorite recipes.

    * When I'm on the /favorites page:
        * I can see all recipes I have favorited.
            * So that I can easily access them.
# Comments
## Create Comments
* As a logged-in user, I want to post comments on recipes.

    * When I'm on a recipe page:
        * I can write and submit a comment.
            * So that I can share my feedback or thoughts about the recipe.
## View Comments
* As a logged-in or logged-out user, I want to view comments on recipes.

    * When I'm on a recipe page:
        * I can read comments from other users.
            * So that I can engage with the community and see their feedback.
## Edit Comments
* As a logged-in user, I want to edit my comments.

    * When I'm on a recipe page:
        * I can click "Edit" to modify my comments.
            * So that I can correct any errors or update my feedback.
## Delete Comments
* As a logged-in user, I want to delete my comments.

    * When I'm on a recipe page:
        * I can click "Delete" to remove my comments.
            * So that I can remove comments that are no longer relevant.
# Search
## Search Recipes
* As a logged-in user, I want to search for recipes.

    * When I'm on the /search page:
        * I can enter keywords to find recipes.
            * So that I can discover new recipes based on my search criteria.
## Filter Search Results
* As a logged-in user, I want to filter search results.

    * When I'm on the /search page:
        * I can filter recipes by ingredients, tags, or categories.
            * So that I can find recipes that meet specific criteria.