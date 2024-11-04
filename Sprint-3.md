# 1.New Features Implemented

### AI bot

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
- Allow funtionalities to work within limits (cannot recieve messages while offline)

### Information: 
- Notification of working offline
- Load information saved in chache online
- Reconnect to information online as soon as connection is restored

### News: 
- Notification of working offline
- Reconnect to information online as soon as connection is restored


# 3. New BD Questions

### Santiago: 
Type 1: During which hours do users most frequently use the chat feature concurrently?
This question allows us to analyze the concurrency of the app, and if needed so it allows us to identify the moments of the day where we should scale the server so the app doesn't have any performance issues.

According to analytics its 3pm.

### Carlos:
Type ** (2 + 4): Which news category is the most read across our users from the News tab?
Getting insights from this BQ we can decide which news category should be updated more frequently and which should have more news available.

# 4. Multi-Threading


# 5. Local Storage 

For local Storage strategies, user preferences were implemented. Specifically, in the Kotlin app SharedPreferences where added too the Information tab on the app to store the order in which the different sections are displayed, which change its order depending on the number of times our user clicks on it. With this strategy the order is being kept between sessions.

# 6. Caching
Caching is implemented in the chat in complement with eventual connectivity. When there is internet connection, the information about the chats and the users is saved in the cache directory. If connection is lost or the app is opened without connection, the information is loaded from the cache directory. As soon as connection is restored, the information is saved back to firebase and the cache is being updated again.


# Ethics video
