# 1.New Features Implemented

### AI bot

### Profile: 
This new functionality allows the user to view his profile information and profile picture

### News


# 2. Eventual Connectivity

### Chat: For the chat the eventual connectivity strategies are the following:
- Notification of working offline
- Load information saved in chache online
- Reconnect to information online as soon as connection is restored
- Update information changed offline
- Allow funtionalities to work within limits (cannot recieve messages while offline)



# 3. New BD Questions

### Santiago: 
Type 1: During which hours do users most frequently use the chat feature concurrently?
This question allows us to analyze the concurrency of the app, and if needed so it allows us to identify the moments of the day where we should scale the server so the app doesn't have any performance issues.

According to analytics its 3pm.



# 4. Multi-Threading


# 5. Local Storage 


# 6. Caching
Caching is implemented in the chat in complement with eventual connectivity. When there is internet connection, the information about the chats and the users is saved in the cache directory. If connection is lost or the app is opened without connection, the information is loaded from the cache directory. As soon as connection is restored, the information is saved back to firebase and the cache is being updated again.


# Ethics video
