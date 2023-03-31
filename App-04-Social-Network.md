# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be replaced by the student*      
![image](https://user-images.githubusercontent.com/116365231/229191851-a4597076-38db-4d46-83f2-3b3650ef3d33.png)


### UML: Class Diagram
*to be replaced by the student*      
![image](https://user-images.githubusercontent.com/116365231/229187619-d0133720-d08e-4a3f-902c-f8300c158d34.png)

## Testing

### **Remove a post**
![Remove a post](https://user-images.githubusercontent.com/116365231/229191993-327f0c3b-ec0d-4322-8254-1d068e688354.png)

### **Display a users post**
![Display a users post](https://user-images.githubusercontent.com/116365231/229192008-e77caba8-effb-4b19-87d0-87c42322643a.png)

### **Comment on a post**
![Commented post](https://user-images.githubusercontent.com/116365231/229192017-47f972b6-7b3b-405e-a9d7-db0c8b63a644.png)

### **Unlike a post**
![Unliked Post](https://user-images.githubusercontent.com/116365231/229192028-232ad2c0-c0f6-42fd-915f-ec245eb31a1c.png)

### **Like a post**
![Liked Post](https://user-images.githubusercontent.com/116365231/229192047-3131d7b1-01cf-4400-93b5-a2a3c73013f6.png)

### **Add a photo post**
![Add Photo](https://user-images.githubusercontent.com/116365231/229192054-111a18ba-651c-4407-84a3-67d9a96ed332.png)

### **Add a post**
![Adding Post](https://user-images.githubusercontent.com/116365231/229192075-6ffc873d-dab2-422f-9c06-8a74ab2438e4.png)


### Black Box Testing
*NONE*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension - search for post between certain dates
2. Extension - add the option to return to the main menu for all apps
3. Extension - Web app version
4. Extension - See only posts with more than 10 likes
5. Extension - See Most liked photo posts