![](https://raw.githubusercontent.com/JoeLee1994/li-zhuoyi-webdev/21a2cf644c3a1b40514f3c9e2873eb3dcb1c8049/public/project/diagram.png)

# Description
1. 3 users admin, movie publisher and Normal user （all of them are person）
2. 4 domain objects: movies, reviews and cities and cinemas.
3. Admin can CRUD other 2 users and all domain objects.
   Movie publisher can see the popularity of a movie. 
   Normal users can write reviews, create favorite movies/cities/cinemas lists. And they can follow another user. 
4. Movies has many attributes like title, reviews and plot, etc.
   Reviews has many attributes like reviewerId, content and movieId.
   City has all cinema information in that city.
   Cinema has all movies on show in that cinema.


