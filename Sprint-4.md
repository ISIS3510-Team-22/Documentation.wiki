# 1.Value proposition




# 2. Micro optimizactions

## Kotlin:
### First Analysis

#### Scenario:
In order to test the performance of our app we followed this scenario:
1. Open the app
2. Sign in
3. Open the information screen and open a subview
4. Open the contact list
5. Select a chat
6. Send a message
7. Open the news screen and scroll
8. Open the AI chat bot
9. Send a message
10. Get a response


![image](https://github.com/user-attachments/assets/22ea8e32-6bf2-49e9-a602-407fd70253db)

![image](https://github.com/user-attachments/assets/1c748573-ca71-4c96-bfaa-9a987453df29)

![image](https://github.com/user-attachments/assets/d80b81fd-7407-4b99-a9a2-3cdc574b52b9)

![image](https://github.com/user-attachments/assets/b308fedc-c170-4130-aca8-ccc72ff0254a)

![image](https://github.com/user-attachments/assets/bad268a8-14a8-45f6-bde6-5402b8ddc992)


### Changes Made

### Final Analysis

## Flutter:
### First Analysis

### Changes Made

### Final Analysis


# 3. New Features with eventual connectivity

### Santiago: Comments
The new functionality is about making comments for universities in the information screen. This functionality includes seeing comments for the universities in the detailed view, adding likes to posted comments and creating new comments with text and rating in a different view. The eventual connectivity strategy is network falling back to cache and when there is no internet, it lets the user know and the functions of adding likes and comments are disabled.


### Germán: Camera view
This new functionality consists on being able to open the use the phone's camera sensor in order to capture a profile picture within the app. The eventual connectivity strategy is network falling back to cache, to be able to store the profile picture locally when possible. As for the access to the camera view, it is network only, since it is not possible to upload a profile picture unless having an stable connection. 


## Multithreading: Santiago
Multithreading is applied in the CommentViewModel for the function of fetching the comments. This is due to the fact that the information is brought from firebase so it uses viewModelScope.launch to create a new thread so it doesn´t block the main one in case there is an error while loading information or if it takes too long.

![image](https://github.com/user-attachments/assets/83ecffac-ef40-4ea2-b542-4349cd54815a)


## Local Storage: Germán
Applied to the storage of the profile picture on device. This by using SharedPreferences and storing the image locally for future use. This way, whenever there is no connection it'll be possible to view the saved picture and profile information.
![image](https://github.com/user-attachments/assets/e0663f29-9ff5-4a7a-9cdb-8807bff64562)

## Caching

# 4. New BD Questions

### Santiago:
Type 2: Which comments per university are the most popular ones?

### Germán
Type 1/3: How many times per week does a user change their profile picture?

# 5. Summary

a. List all the features that you will deliver in this sprint (including those that you already had in Sprint 2, You should differentiate which functionalities correspond to Sprint2 , which to sprint 3 and which to sprint 4).

Sprint 2:
- Chat
- Contact list
- Log in
- Sign up
- Log out
- Information

Sprint 3:
- Profile information
- AI chatbot
- News

Sprint 4:
- University information
- Camera for profile
- Comments




# Ethics video

https://github.com/user-attachments/assets/6303add9-6269-4c32-be21-bd70b60bfd1b



