# 1.Business Questions to be implemented

### Type 1:
Which is the OS distributions of the users of the app?


### Type 2:
Which sections of the app do users spend most of the time on?

### Type 3:
How many comments are left per university on the app?

How often are the geographical chat suggestions being used and how active do they remain?

### Type 5 (*): 
Which are the main countries exchange students visit?

How often do users access the information databases and guides provided?

# 2. Analytics Pipeline


<img src=https://github.com/user-attachments/assets/c0f083cb-20cb-4549-8e24-c97cb8b7bc23 width=900>



# 3. Architectural design

### Architecture Style
**Client-Server**: We decided to immplement this architectural style due to some of the pros it gives us, they are:
- Scalability : Thinking about the deployment servers can be scaled independently of the client. As user demand grows, you can add more resources to the server without affecting the client-side applications.
- Data centralization : All data processing and storage occur on the server, ensuring consistency and making it easier to manage data security, backups, and version control.
- Cross platform support : The server can interact with multiple platforms (iOS, Android, web) by providing a common API, making it easier to develop and maintain multiple versions of the mobile app, which is particularly useful since we will develop the app using cross platform languages.

![Arquitectura](https://github.com/user-attachments/assets/561891cd-addd-4192-97c8-1917527e50e1)

### Design tactics

### Design patterns to implement
**MVVM:** As recommended by google, the app will have the presence of view models to manage the flow of information from the UI and the Model. Thus 
reducing the responsibility that each class has to take care of.

**Singleton:** Since there is only 1 database to gather and unify the data and info for both platforms, so we get riod of posible inconsistences on the 
information shown on any of the platforms.

**Dependency injection** : This pattern gives us some advantages when developing, for example it improves maintainability, improves code reusability, testability and reduces coupling.

**Factory pattern** : This pattern provides a clean way to convert raw data (from Firestore) into well-formed objects, making it easier to handle future changes in the object structure or data validation.

# 4. List of implemented Features

### Chat
This view will show a chat with other exchange students, sorting it by who is closer to the user's location

### Authentication
This view will take care of securing the user's information and adding the possibility to access the session from any platform and device


### Information
This view will provide general information to adapt to a new environment. 


# Ethics video

[Click here to get the video](https://github.com/user-attachments/assets/9d49f659-c9b6-46bc-8bef-edb7a7450bf1)

