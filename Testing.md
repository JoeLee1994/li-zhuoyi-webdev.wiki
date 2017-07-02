# i.	A user related to another user, e.g., a fan follows their favorite cricket player, a manager gives an employee a raise, an airbnb guest leaves a message for their host, etc.
A user can follow a normal user or admin or a movie publisher. On homepage, click search user. Type the name of the user you want to follow, and follow /unfollow the user by click the star.


# ii.	A user searches for list of domain objects that match a criteria, e.g., search for movies with a title, search for events around boston, search for restaurants near me, etc.
On homepage, click movie to search for movies with a title. click city&cinema to search for all cinemas in a city with city name and click the cinema to search for detailed information of that cinema by cinemA id which is from third-party API.


# iii.	A user views details of a particular domain object listed in the search results, e.g., clicking on a particular movie displays more details of the movie, clicking on a particular restaurant displays more details for that restaurant, etc.
clicking on search city displays more details of the city(Since the most important information is all cinemas in that city, I believe a detail page for city is not necessary and I display details of a city in the search page. But I created detail pages for movies and cinemas. )
Clicking on a particular movie displays more details of the movie.
Clicking on a particular cinema displays more details of the cinema.

# iv.	A user views all domain objects related to the user, e.g., a critic sees all their movie reviews listed in their profile page, a buyer sees all orders and/or items listed in their profile page, etc.
A normal user sees all their movie reviews, favorite movies/cities/cinemas/followings/followers listed in their profile page.


# v.	A user views all other users related to the user, e.g., a fan sees all their favorite football (soccer) players in their profile page, a social network user sees all other users they are following and sees users that are following them, etc.
A publisher views all the movies in database and their popularity.


# vi.	A user related to a domain object, e.g., a user bookmarks their favorite book, a user creates a playlist, a buyer buys a product.
A user likes movies/cities/cinemas. 
A users writes reviews.

# vii.	A domain object related to another domain object, e.g., add a song to a playlist, an order that contains several products, a recipe that contains several ingredients, etc.
Movies have reviews. A City has cinemas. A Cinema has on-show movies.

# viii.	An admin creates a user
# ix.	An admin lists all users
# x.	An admin edits/updates a particular user
# xi.	An admin removes a user
Log in as an admin user. Click back button to go to homepage. Click on admin button on navbar and go to admin page. Click user to manage users. Click favorite movies/cities/cinemas to manage user's favorite lists. Click follow to manage relations between users. Click reviews to manage a review for a movie written by a user.

