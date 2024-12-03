# 1.Value proposition

The value proposition we propose is through ads. Specifically this ads will be targeted geographically since we have the user locations and they will be distributed all over the world. After analizing the most frecuent locations or cities students spend their time in, we can make alianzes with companies nearby so we can show specialized ads in the app and with the chatbot specialized recomendations. In addition there is a one payment to get rid of the ads.


# 2. Micro optimizactions

## Kotlin:
### First Analysis

#### Scenario:
In order to test the performance of our app we followed this scenario:
1. Open the app (10s)
2. Sign in (15s)
3. Open the information screen and open a subview (26s)
4. Open the contact list (33s)
5. Select a chat (36s)
6. Send a message (40s)
7. Open the news screen and scroll (46s)
8. Open the AI chat bot (50s)
9. Send a message (55s)
10. Get a response (57s)

#### CPU Usage and Display:
![image](https://github.com/user-attachments/assets/22ea8e32-6bf2-49e9-a602-407fd70253db)

In this profiler setting we can analyze two things. Let's start with the CPU usage, observing the graph we can see an okay CPU usage that is around 50%. In the first few actions From opening to viewing the information screen, we see the least usage. Then from the contacto list to sending a usage is the meduim CPU performance. Finally from the news to the end of the scenario we see the most usage. This is probably due to the amount of internet connection used and the rendering of images, especially the webview in the news.

Watching the display, we can see there are few janky frames and moslty belong to the action of opening the app for the first time and for loading screens that use an animation. Other than that the app has good display performance.

#### Threads:
![image](https://github.com/user-attachments/assets/1c748573-ca71-4c96-bfaa-9a987453df29)

When analyzing multithreading components, we can see a very high usage of this, in total we used 136 threads. First let's take a look at the two main threads, the main thread and the rendering thread. We can see a very high usage of both but alse we see a variety of tasks and a quick switch between these. This means that no action occupies the main threads for to long and no blocks were caused.

![image](https://github.com/user-attachments/assets/d80b81fd-7407-4b99-a9a2-3cdc574b52b9)

Now let's take a look at one of our main async threads, the FirestoreWorker. This thread is what allows us to fetch data from our firestore DB and update this data in an asynchronous way without blocking the main thread or the app. As we can see this thred is frecuently used as most of our information is stored in Firestore and is fetching or updating constantly.

#### CPU Cores:
![image](https://github.com/user-attachments/assets/b308fedc-c170-4130-aca8-ccc72ff0254a)

Analyzing the CPU cores we can see that work is being distributed between the cores, although this distribution is unequal most likely to our event driven threads. However this distribution of work also helps performace since no core is saturated.

#### Process Memory RSS
![image](https://github.com/user-attachments/assets/bad268a8-14a8-45f6-bde6-5402b8ddc992)

When taking a look into our memory usage we can see a stable usage over time, which suggests that there are no memory leaks present in the scenario. Focusing in our allocated memory we can also see a high consistency, which reflect good allocation for tasks. Checking the file mappings we can see that we have usage for shared resources and operations. Finally the swapped memory is 16MB which means only a small portion is being offloaded to a slower storage for backgorund tasks.


### Changes Made

We went through each file for our screens and made sure there was not any unnecesarry comments or unused functions, variables, etc. in order to try to reduce the apk size. The size reduction was not amazing, but we could compress it a bit:
This is the APKs size before:

![image](https://github.com/user-attachments/assets/629fb2d3-22c8-4e7b-975e-aa1980633fc0)

And this is the APKs after the micro-optimization:
![image](https://github.com/user-attachments/assets/b3ae2312-6d10-4f71-a7dd-d0b1fa9a2096)




### Final Analysis
#### CPU usage:
![image](https://github.com/user-attachments/assets/3658f9bf-c7e6-4d0f-a03c-392f5c6d1fe4)
 We see that after the micro-optimizations we are getting practically no Janky frames

#### Threads:
![image](https://github.com/user-attachments/assets/5f8e788d-5972-452d-8212-2a61c4c44a6e)
We see there are more Threads running, which comes from the optimizations to use more Coroutines and other performance strategies. As for the FireStoreWorker thread, one of our main async threads, is being called less times thanks to local storage and cache strategies implemented.
![image](https://github.com/user-attachments/assets/9de6bd50-caff-484f-b282-fa4a48366262)


#### CPU Cores:
![image](https://github.com/user-attachments/assets/b34dfec4-6b9e-4b07-a247-9f7ecdf9b1ff)
Analyzing the CPU cores we can see that work is being distributed between the cores and it is now being distributed more equally throughout cores

#### Process Memory (RSS)
![image](https://github.com/user-attachments/assets/95f4d2b6-eca8-4ab7-9ce1-395c6c6599e2)
As for process memory we can see that it slighlty decreased, comparing it to the graph before the micro-optimizations.

## Flutter:
### First Analysis

### Changes Made

### Final Analysis


# 3. New Features with eventual connectivity

### Santiago: Comments
The new functionality is about making comments for universities in the information screen. This functionality includes seeing comments for the universities in the detailed view, adding likes to posted comments and creating new comments with text and rating in a different view. The eventual connectivity strategy is network falling back to cache and when there is no internet, it lets the user know and the functions of adding likes and comments are disabled.


### Germán: Camera view
This new functionality consists on being able to open the use the phone's camera sensor in order to capture a profile picture within the app. The eventual connectivity strategy is network falling back to cache, to be able to store the profile picture locally when possible. As for the access to the camera view, it is network only, since it is not possible to upload a profile picture unless having an stable connection. 

### Alan: Camera option - Cache
This new functionality is about being able to open the use the phone's camera in order to capture a profile picture within the app. The eventual connectivity strategy is network falling back to cache, to be able to store the profile picture locally when possible. As for the access to the camera view, it works without or with connection, but the image will only get updated once the user has network connection. When there is no internet connection it will remain in cache until the connection is back

### Camilo: Universities Information
This new view shows detailed information about each university on the database. This view displays the name of the university, the country, the city and the number of students the university have, also shows an image of the campus. On this view we can also see the reviews that the students leave about each university with a rating and a comment about what the students think about this university.

###Sebastian: Add an university review
This new functionality allows the user to rate their experience in the different universities, for that they will fill a form with a rate number in scale from 0 to 5 and add a comment about the university. The eventual connectivity strategy is network falling back to cache, this allow to upload the review to the database when the connection com back and this avoid the lost of the review due to connection problems.

## Multithreading: Santiago
Multithreading is applied in the CommentViewModel for the function of fetching the comments. This is due to the fact that the information is brought from firebase so it uses viewModelScope.launch to create a new thread so it doesn´t block the main one in case there is an error while loading information or if it takes too long.

![image](https://github.com/user-attachments/assets/83ecffac-ef40-4ea2-b542-4349cd54815a)


## Cache: Germán
Applied to the storage of the profile picture on device. This by using SharedPreferences and storing the image locally in cache for future use. This way, whenever there is no connection it'll be possible to view the saved picture and profile information as long as it has been preloaded beforehand.
![image](https://github.com/user-attachments/assets/e0663f29-9ff5-4a7a-9cdb-8807bff64562)

## Local Storage: Carlos
Shared preferences where applied to let the user know which university was the last visited on the University details screen (the one where the comments are displayed). The SharedPreferences we previously had was extended to support this new functionality, as seen in the following picture:
![image](https://github.com/user-attachments/assets/42331a71-afd6-4410-9f62-441e30de68e6)
Multi-Threading was also applied by using Coroutines as seen here:
![image](https://github.com/user-attachments/assets/148f6a8b-91b5-4171-b91e-cc460f9da435)


## Multithreading: Camilo
Multithreading is applied on the view of the lists of universities, where you can filter by name the displayed list of universities. When you filter the universities by its name, the query you give to the search bar is sended to the database, so the developers can see what are the most searched universities on this feature. The way this is done is through multithreading since is done using futures, so everything is asynchronically to the main thread, avoiding bugs on the UI.
![image](https://github.com/user-attachments/assets/f305ee6b-d372-4594-a8c3-39f8b4797346)

Also we use futures for connectivity checking on this view so we can check the connectivity of the device asynchronically.

![image](https://github.com/user-attachments/assets/09629fcb-935e-483c-9c63-b2fa878a8223)

## Local storage: Sebastian
We use Local storage with hive at the moment when the user lost the internet connection and was writing a review this will be stored and when the connection come back this will be upload.

![image](https://github.com/user-attachments/assets/a3f02732-9eef-4034-b5a4-e8ec7bf44b9f)


# 4. New BD Questions

### Santiago:
Type 2: Which comments per university are the most popular ones?

### Germán
Type 1/3: How many times per week does a user change their profile picture?

### Carlos:
Type 4: How many comments are left per university on the app?

### Camilo:
Type 3: What are the most searched universities on the search bar of the universities info view?

### Alan:
Type 3: What percentage of users utilize the camera option compared to the gallery for profile photo updates?

### Sebastian:
Type 1: What percentage of review submission attempts fail due to connection issues or technical errors?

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


# Bonus Video

https://github.com/user-attachments/assets/26293509-c4ef-4bb7-a2c3-e83a963c17cc