# My Movies Collection API
My Movies Collection is an online application that allows users to keep track of and organize their movie and TV collections. Users can keep track of their digital movies and TV shows, hard copy movies and TV shows, and list movies and TV shows that they don't have but want. The My Movies Collection API allows developers to access and integrate the functionality and data of the My Movies Collection with other applications. The available API methods are listing movie and TV collections, checking and unchecking the status of the movies and TV shows, and marking items as "seen."




# Description of My Project
My Movies Collection API will be used as the fundamental api of my final project. Users are able to use third-party platform to log in and keep track of their favorite movies and TV shows, hard copy movies and TV shows, and list movies and TV shows that they don't have but want. Also, there exist a large amount of movie collections for users to check and uncheck the status of the movies and TV shows, and mark items as "seen", "like" or "unlike". 

This application not only consists of a large amount of old movies but also those latest ones. Each movie is linked with the movie itself and their movie trailers. Users can rate the movie and write reviews for it. Combining difference between the ratings for trailers and the movie itself and those reviews, User can roughly get to know whether the movie is interesting and then decides to see the movie or not. What's more, to keep the freshness of that new movie, the review part is divided into two parts. One is for short review(one-sentence review) and the other one is long review. The former one is for people who wants to know whether the movie is worthwhile to watch but doesn't want to know the plot of that movie. The latter one is for users who have already watched the movie. Then can discuss the plots in the movie and their questions of that movie. People can like or unlike those reviews. Thus, reviews can be listed in the order according to number of its likes.

On the page of one particular movie, we are able to see the castings, movie trailers, music in the movie, interesting picture in the movie and those famous reviews. And at the bottom of that app, users can find some links related to that movie, for example, users can go to a cinema website to buy tickets for the movies which are still on show.

Further more, users can make a favorite collection which consists of all the movies that he/she likes. Users are allowed to share their collection with other users.

# Problem Statement
Movie audience can share their ideas towards movies and interact with movie publishers.

# Proposed Solution
Create different users for Movie Audiences and Publishers.

# Domain Objects
1.movies/trailers
2.favorite movie collections
3.Movie songs



# Human Users
1. Admin
2. Movie publisher
3. Movie audience

# Goals for users
1. Delete faked reviews;
   Delete movies which are not good for audience and society;
   List/create/remove/update Movie publishers and Movie audiences.

2. publish movie trailers;
   publish movie music;
   publish movie pictures;
   answer questions from audience.

3. create favorite movie collection;
   write movie reviews;
   download movies and music.

# Relations with other users
1. Delete faked reviews from Movie audiences;
   Delete movies which are not good for audience and society from Movie publisher;
   List/create/remove/update Movie publishers and Movie audiences.

2. Send messages to Admin to publish movie trailers, music, pictures;
   Answer questions from Movie audience.

3. Send messages to Admin to post reviews, create favorite movie collection and download movies and music;
   Ask Movie publisher questions about movie.

# Relations with domain objects
1. Delete faked reviews from Movie audiences;
   Delete movies which are not good for audience and society from Movie publisher.

2. Upload movies music, pictures and movies trailers;
   Answer questions.

3. Watch movies, trailers and pictures and listen to music;
   Write reviews;
   create favorite movie collection;
   Ask questions.

# Relations with other domain objects
1. A movie can be put in different collections;
   A movie has many songs.

2. A collection has many movies;
   A collection has many songs.

3. A song can be put in different collections;
   A song can be embedded in different movies.




   



 








 
 