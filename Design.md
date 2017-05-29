![](https://github.com/JoeLee1994/li-zhuoyi-webdev/blob/master/public/project/design%20diagram.png?raw=true)
#  Description
1. 3 users admin, movie publisher and movie audience
2. 3 domain objects; movies, reviews and songs
3. Admin can CRUD other 2 users and all domain objects.
   Movie publisher can send requests to admin to post movies and songs to audience and they can watch reviews. 
   Movie audience can send write reviews, listen to songs and watch movie information and they can create movie 
   collections and recommend certain movies to other audiences, and ask movie publisher questions.
4. Movies has many attributes like Name Trailers, Songs, Pictures, Actors, Directors, Reviews and collection.
   Song has many attributes like Name, Singer, and belong to which movie.
   Reviews has many attributes like audience ID, rating and the review text.
