
## movie-list

available

dart

1.25 kB

1

Recommended duration: 2026-04-02 to 2026-04-04

### Overview

Movie List is a Flutter application that reads movie data from a JSON file and displays it in an interactive list. The app features a home page with top-rated movies sorted by rating, a detailed movie page with navigation, and a search bar with case-insensitive partial matching. It introduces working with JSON serialization, asynchronous data loading, and multi-route navigation in Flutter.

### Role-play

You have been brought on as a mobile developer at a streaming platform startup. The team needs a prototype app that showcases their movie catalog from a JSON data source. Your task is to build a polished movie browsing experience with search functionality and detailed movie pages that the team can demo to potential investors.

### Learning Objectives

Through this project, you will learn to:

-   **Implement**  JSON serialization and deserialization in Flutter
    
-   **Design**  multi-route navigation with data passing between screens
    
-   **Build**  a ListView that displays data loaded asynchronously using FutureBuilder
    
-   **Integrate**  search functionality with case-insensitive partial matching
    
-   **Analyze**  layout constraints to prevent widget overflow
    

### Instructions

You will develop a fully functional app that uses a JSON file to display information about movies. You will be given a  [`movies.json`](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/movie-list/movies.json)  file with information about different movies. Your app must have the following features:

-   Display the top-rated movies with descending rating on the home page of the app.
    
-   By tapping on a movie, a new route with more detailed information regarding the movie must be displayed.
    
-   Include a search bar to search for movies by name. The search function must return movies whose name includes the entered string. For example, if "vatar" is searched, "Avatar" must be included in the response. The search function must work like  **SQL's ilike**  comparison.
    

#### ListView

Create a  `ListView`  which displays the  `image`,  `title`, and  `genre`  of movies from the given  [`movies.json`](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/movie-list/movies.json)  file. To create the  `ListView`, you must create a  `Movie class`  with the following properties:

`class Movie { final String genre; final String imdbRating; final String title; final String poster; Movie(this.genre, this.imdbRating, this.title, this.poster); }`

You must also add a  `fromJson`  method to the Movie class for  [JSON serialization](https://flutter.dev/docs/development/data-and-backend/json).

Once you have the  `Movie class`, use  [FutureBuilder](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html)  to wait for data from the JSON file and then display it once loaded.

#### Movie Page

Create a page with detailed information about the movie.

-   The page must display an image of the movie and at least  **five parameters**  from the movie's information (e.g., year, main actors, plot, runtime, awards).
    
-   If the information does not fit on one page, use a scroll bar to show all the content.
    
-   The  `AppBar`  on this page must display the  **name of the movie**  and a  **back button**.
    

**Note:**  Widgets must not be  [overflowed](https://blog.flutterflow.io/preventing-layout-overflows/)  on any screen.

### Bonus

Enhance your Movie List app with these optional features:

-   **+**  Use a database to store movie data instead of a JSON file for better performance and scalability.
    
-   **+**  Add navigation transitions when switching routes.
    
-   **+**  Implement back navigation.
    
-   **+**  Animate overscroll behavior.
    

### Submission

The project must be a valid Flutter project that builds and runs successfully. Include the  `movies.json`  file and a  `README.md`  with project documentation.

### Tips

-   Parse the JSON file using  `rootBundle.loadString`  from  `flutter/services.dart`  and decode it with  `jsonDecode`.
    
-   Sort the movie list by  `imdbRating`  in descending order before displaying.
    
-   Use  `toLowerCase()`  on both the search query and movie titles for case-insensitive matching.
    
-   Wrap long content in  `SingleChildScrollView`  to prevent overflow on the movie detail page.
    
-   Test the search with partial strings to ensure ilike-style matching works correctly.
    

### Resources

-   [Navigate with named routes](https://flutter.dev/docs/cookbook/navigation/named-routes): Flutter cookbook for route-based navigation.
    
-   [ListView](https://api.flutter.dev/flutter/widgets/ListView-class.html): Flutter widget for building scrollable lists.
    
-   [JSON Serialization](https://docs.flutter.dev/development/data-and-backend/json#serialization): Official guide for parsing JSON data in Flutter.
    
-   [Routes/Push](https://docs.flutter.dev/development/ui/navigation): Flutter navigation and routing documentation.
    
-   [AppBar actions](https://docs.flutter.dev/development/ui/widgets/material#AppBar): Material Design AppBar widget reference.
    
-   [Futures, async](https://dart.dev/codelabs/async-await): Dart codelab for asynchronous programming.
    
-   [FutureBuilder](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html): Flutter widget for building UI based on async data.
    

### AI Prompts For Learning

-   "Explain how to load and parse a local JSON file in Flutter using rootBundle and FutureBuilder, and describe how to map the parsed data into Dart model objects."
    
-   "Describe how to implement a search bar in Flutter that filters a list of items using case-insensitive partial string matching, similar to SQL's ILIKE operator."