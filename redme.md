
Quizz App is a Flutter application that presents users with true or false questions across multiple categories. The app tracks scores, provides feedback on answers, and displays results at the end of each quiz. It solves the problem of creating an interactive, stateful mobile experience with navigation between multiple screens.

### Role-play

You have just joined a small edtech startup as a mobile developer. The founder wants a prototype quiz app to demonstrate to investors. Your task is to build a polished, category-based true/false quiz app that tracks user scores and provides instant feedback. The product needs to feel complete and professional for the demo.

### Learning Objectives

Through this project, you will learn to:

-   **Implement**  stateful widgets to manage changing app data
    
-   **Design**  multi-screen navigation using Flutter routing
    
-   **Build**  interactive UI elements with user input and feedback
    
-   **Analyze**  data models to structure questions and categories
    

### Instructions

#### Part 1: Data Models

Create two model classes to structure your quiz data:

-   The app must feature at least 5 different categories that users can select from the main page (e.g., history, culture, math, geography).
    
-   The app must feature at least 10 questions per category.
    
-   Appropriate names and images must be added to all selected categories.
    
-   Upon selecting a category, the app must display the corresponding image for that category, along with the question and true/false buttons.
    
-   After the user answers a question, the app must display whether the answer was correct or incorrect.
    
-   At the end of the quiz, the user must be presented with a score view and a button to return to the main page.
    

#### Categories Page

The Categories page must feature a  **grid list**  view of categories with appropriate images and names.

![](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/quizz-app/resources/quizApp.01.png?raw=true)

The app will have models for  `Question`  and  `Category`, as shown below:

`//models/Question.dart class Question { String question; bool answer; Question(this.question, this.answer); } //models/Category.dart class Category { String name; String imageUrl; List<Question> questions; Category(this.name, this.imageUrl, this.questions); }`

#### Detailed View

After selecting a category, the app navigates to a second route called  `DetailedView`. Here, the corresponding image and question related to the selected category are displayed, along with true/false buttons that allow the user to answer the question.

![](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/quizz-app/resources/quizApp.02.png?raw=true)

When answering a question, the app must display whether the answer was correct or incorrect. For example, change the color of the button or the background so that the user knows which answer is right or wrong.

#### Score View

After the user completes the quiz, a score view is displayed showing the number of correct and incorrect answers.

The score view must include a button that allows the user to return to the main page and start a new quiz.

![](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/quizz-app/resources/quizApp.03.png?raw=true)

**Note:**  Only standard Dart packages (`package:flutter`) are allowed.

You are free to apply any styling of your choice to the app. Make sure the interface is clean, readable, and user-friendly.

### Bonus

Enhance your Quizz App with these optional features:

-   **+**  Add specific images related to each individual question.
    
-   **+**  Add a timer to each question. If the user does not answer within the time limit, the app moves on to the next question automatically.
    
-   **+**  Add difficulty levels (easy, medium, hard) for each category. The questions displayed must match the chosen difficulty level.
    
-   **+**  Create a leaderboard that displays the top scores achieved by different users of the app.
    
-   **+**  Shuffle the questions within each category so that the order is different each time the user plays.
    

### Submission

The project must be a valid Flutter project that builds and runs successfully. Include a  `README.md`  with project documentation.

### Tips

-   Plan your data models (`Question`,  `Category`) before building UI to keep the code organized.
    
-   Use  `Navigator.push`  and  `Navigator.pop`  for routing between the categories page, detailed view, and score view.
    
-   Test with edge cases like answering all questions correctly or all incorrectly to verify score calculation.
    
-   Keep state management simple with  `setState`  for this scope of app.
    
-   Use  `GridView.builder`  for the categories page to create a clean grid layout.
    

### Resources

-   [Widgets](https://docs.flutter.dev/development/ui/widgets): Overview of Flutter widget types and usage.
    
-   [Stateful/stateless widgets](https://docs.flutter.dev/development/ui/interactive#stateful-stateless-widgets): Guide to understanding widget state in Flutter.
    
-   [Routing](https://docs.flutter.dev/development/ui/navigation): Flutter navigation and routing documentation.
    
-   [GridView](https://api.flutter.dev/flutter/widgets/GridView-class.html): Flutter widget for building grid-based layouts.
    
-   [Flutter samples and cookbook](https://docs.flutter.dev/app-architecture/design-patterns): Official examples and recipes for common Flutter patterns.
    

### AI Prompts For Learning

-   "Explain the difference between stateful and stateless widgets in Flutter, and describe when to use each with practical examples involving user interaction and data changes."
    
-   "Describe how to structure a Flutter app with multiple screens using Navigator, including passing data between routes and returning results back to the previous screen."