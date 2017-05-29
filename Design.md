![](https://raw.githubusercontent.com/JoeLee1994/li-zhuoyi-webdev/a96f2ec33e10b4f95e4886112125bc0c9ab7e4f5/public/project/design%20diagram.png)

# Description
1. 3 users admin, movie publisher and movie audience （all of them are person）
2. 3 domain objects: movies, reviews and songs
3. Admin can CRUD other 2 users and all domain objects.
   Movie publisher can send requests to admin to post movies and songs to audience and they can watch reviews. 
   Movie audience can write reviews, listen to songs and watch movie information and they can create movie 
   collections and recommend certain movies to other audiences, and ask movie publisher questions.
4. Movies has many attributes like Name Trailers, Songs, Pictures, Actors, Directors, Reviews and collection.
   Song has many attributes like Name, Singer, and belong to which movie.
   Reviews has many attributes like audience ID, rating and the review text which is about songs and movies.


