
## favorite-images

available

dart

1.25 kB

1

Recommended duration: 2026-04-06 to 2026-04-07

### Overview

Favorite Images is a Flutter application that allows users to build a personal image gallery by taking photos with the camera or selecting images from the device library. The app displays images in a grid, supports full-size viewing with zoom, and introduces working with device hardware and media in a mobile app.

### Role-play

You have been hired as a mobile developer at a photo-sharing startup. The team needs a prototype gallery app that lets users capture or select images and browse them in a clean grid layout. Your task is to build a functional personal gallery with camera integration, full-size image viewing, and zoom support for the investor demo.

### Learning Objectives

Through this project, you will learn to:

-   **Implement**  device camera and gallery access using the  `image_picker`  package
    
-   **Design**  a grid-based image gallery with interactive viewing
    
-   **Build**  full-screen image viewing with pinch-to-zoom functionality
    
-   **Analyze**  platform-specific configuration for iOS and Android media access
    

### Instructions

#### Image Picker

In the first part, you will create an  `AppBar`  with an  **IconButton**. When the user taps the button, they must see two options:

-   Create an  **AppBar**  with an  **IconButton**  for image selection
    
-   When the button is clicked, display  **two options**:
    
    -   **Open the camera**  to take a new picture
        
    -   **Access the gallery**  to choose an existing image
        
-   Use the  **[image_picker](https://pub.dev/packages/image_picker)**  package to implement this functionality
    
-   Display a  **"No images selected"**  message when no images have been loaded
    
-   Camera must work on both  **iOS**  and  **Android**  devices
    

Use the  [image_picker](https://pub.dev/packages/image_picker)  package to implement this functionality. Display a  `"No images selected"`  message if no images have been loaded.

**Note:**  The camera must work on both iOS and Android.

**Note:**  Do not forget to add the required keys to the  `Info.plist`  file under the iOS folder to access the camera and gallery. See the  [Apple documentation](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html)  for reference.

![](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/favorite-images/resources/imageLibrary.01.png?raw=true)

#### Image Gallery

In the second part, you will add the following functionalities:

-   Add the selected image or taken picture to a  `GridList`  to display all images in the collection.
    
-   Implement the ability for the user to tap on an image and view the entire picture in full size.
    
-   Add the ability for the user to zoom in and out of the image to see details more clearly.
    

![](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/favorite-images/resources/imageLibrary.02.png?raw=true)  ![](https://learn.zone01oujda.ma/api/content/root/01-edu_module/content/favorite-images/resources/imageLibrary.03.png?raw=true)

### Bonus

Enhance your Favorite Images app with these optional features:

-   **+**  Add image editing features such as cropping, rotating, or adding filters to images before they are added to the gallery.
    
-   **+**  Implement cloud storage so that images are stored on a remote server rather than just on the device.
    
-   **+**  Add sharing options so that users can share their favorite images on social media platforms or through email or messaging.
    

### Submission

The project must be a valid Flutter project that builds and runs successfully on both iOS and Android. Include a  `README.md`  with project documentation.

### Tips

-   Test the camera on a physical device since emulators have limited camera support.
    
-   Use  `InteractiveViewer`  widget for pinch-to-zoom functionality on full-size images.
    
-   Store image file paths in a list managed by a stateful widget to persist the gallery within a session.
    
-   Handle the case where the user cancels image selection gracefully without crashing.
    
-   Test on both iOS and Android to ensure platform-specific permissions are configured correctly.
    

### Resources

-   [image_picker package](https://pub.dev/packages/image_picker): Flutter package for accessing device camera and photo gallery.
    
-   [GridView](https://api.flutter.dev/flutter/widgets/GridView-class.html): Flutter widget for building grid-based layouts.
    
-   [InteractiveViewer](https://api.flutter.dev/flutter/widgets/InteractiveViewer-class.html): Flutter widget for enabling pan and zoom gestures on child widgets.
    
-   [Info.plist keys](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html): Apple documentation for configuring iOS permissions.
    
-   [Navigation](https://docs.flutter.dev/development/ui/navigation): Flutter guide for routing between screens.
    

### AI Prompts For Learning

-   "Explain how to use the image_picker package in Flutter to access the device camera and photo gallery, including the required platform-specific configuration for both iOS and Android."
    
-   "Describe how to build a zoomable full-screen image viewer in Flutter using InteractiveViewer, and explain how to navigate to it from a grid-based gallery."