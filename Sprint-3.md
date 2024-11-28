# 1.New Features Implemented

### AI bot

This new functionality works by using a chatgpt wrapper and then connecting to the app, allowing the users to make custom requests about the application process, and which places of interest to visit while abroad.

### Profile: 
This new functionality allows the user to view his profile information and profile picture

### News:
This new functionality lets our users access some updates on information regarding news our users may be interested.


# 2. Eventual Connectivity

### Chat: For the chat the eventual connectivity strategies are the following:
- Notification of working offline
- Load information saved in chache online
- Reconnect to information online as soon as connection is restored
- Update information changed offline
- Allow functionalities to work within limits (cannot receieve messages while offline)

### Information: 
- Notification of working offline
- Load information saved in chache online
- Reconnect to information online as soon as connection is restored

### Profile:
- Saved data on local cache
- Upload of data as soon as connection is back

### News: 
- Notification of working offline
- Reconnect to information online as soon as connection is restored

### AI Chat:
- Allow functionalities to work within limits (Messages are sent while offline and then responded once connection is back)

### Login and Sign up:
- Notification of working offline
- Cannot access this features while offline
- Save profile information once logged in

# 3. New BD Questions

### Santiago: 
Type 1: During which hours do users most frequently use the chat feature concurrently?
This question allows us to analyze the concurrency of the app, and if needed so it allows us to identify the moments of the day where we should scale the server so the app doesn't have any performance issues.

According to analytics its 3pm.

### Carlos:
Type ** (2 + 4): Which news category is the most read across our users from the News tab?
Getting insights from this BQ we can decide which news category should be updated more frequently and which should have more news available.

### Germán:
Type 1: What is the distribution of Android devices where our app is installed?
This question provides information about the fragmentation of the devices that are being used and allows to concentrate on specific device characteristics to optimize for

### Camilo:
Type 2: Which are the most viewed sections of information feature?

### Sebastián:
Type 1: What is the avarage response time for the caht AI? This question provides information of the model performance on every session. That later can be used for analyze if upgrade the model

### Alan:
Type 3: Has app usage increased with the introduction of the editable profile feature? This question focuses on the value added by the profile edit feature, showing if it contributes to retaining active users. If the feature has led to increased engagement, this insight can justify similar enhancements, encouraging user retention by giving users greater control over their experience.

# 4. Multi-Threading

We implemented multithreading in multiple parts of the code using the function viewModelScope.launch, this function allows for the creation of a courroutine that starts a new thread without blocking the main one. That way multiple process can happen at the same time. one example can be getMessages:
![image](https://github.com/user-attachments/assets/d74a3e3f-ed2b-4ce1-b120-eb2d0991ca0a)
This function constantly looks and shows the messages, it has to be on a separate thread so processes like sending a new message can also be done while seeing the previous messages.

In the Flutter application, we frequently use Future and await to manage various functionalities in the app. For instance, we utilize **Future** functions to handle the eventual sending of messages in the app's chat feature. Below is a snippet of the corresponding code:

![image](https://github.com/user-attachments/assets/32205bad-07e7-40b6-ae9f-aa24b1adef10)

Additionally, we use **await** in processes that require device location permissions. This ensures the app waits until the user grants the necessary permissions, preventing the app from freezing or being blocked. Here is an example of this implementation:

![image](https://github.com/user-attachments/assets/def565bd-534a-4b51-a993-a034cea85205)


# 5. Local Storage 

For local Storage strategies, user preferences were implemented. Specifically, in the Kotlin and Flutter app SharedPreferences where added too the Information tab on the app to store the order in which the different sections are displayed, which change its order depending on the number of times our user clicks on it. With this strategy the order is being kept between sessions.

# 6. Caching
Caching is implemented in the chat in complement with eventual connectivity. When there is internet connection, the information about the chats and the users is saved in the cache directory. If connection is lost or the app is opened without connection, the information is loaded from the cache directory. As soon as connection is restored, the information is saved back to firebase and the cache is being updated again.


# Ethics video

https://github.com/user-attachments/assets/46636e00-0d90-4aaa-aba1-85d1091a1855

