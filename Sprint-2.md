# 1.Business Questions to be implemented

### Type 2:
Which sections of the app do users spend most of the time on?

### Type 3:
How many comments are left per university on the app?

### Type 5 (*): 
Which are the main countries exchange students visit?

# 2. Analytics Pipeline




# 3. Architectural design

### Architecture design

### Design tactics

### Design patterns to implement
**MVVM:** As recommended by google, the app will have the presence of view models to manage the flow of information from the UI and the Model. Thus 
reducing the responsibility that each class has to take care of.

**Singleton:** Since there is only 1 database to gather and unify the data and info for both platforms, so we get riod of posible inconsistences on the 
information shown on any of the platforms.


# 4. List of implemented Features

### Chat
This view will show a chat with other exchange students, sorting it by who is closer to the user's location

### Authentication
This view will take care of securing the user's information and adding the possibility to access the session from any platform and device


### Information
This view will provide general information to adapt to a new environment. 
