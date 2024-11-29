# 1.Value proposition




# 2. Micro optimizactions

## First Analysis

## Changes Made

## Final Analysis



# 3. New Features with eventual connectivity

### Santiago: Comments
The new functionality is about making comments for universities in the information screen. This functionality includes seeing comments for the universities in the detailed view, adding likes to posted comments and creating new comments with text and rating in a different view. The eventual connectivity strategy is network falling back to cache and when there is no internet, it lets the user know and the functions of adding likes and comments are disabled.

## Multithreading: Santiago
Multithreading is applied in the CommentViewModel for the function of fetching the comments. This is due to the fact that the information is brought from firebase so it uses viewModelScope.launch to create a new thread so it doesn´t block the main one in case there is an error while loading information or if it takes too long.

![image](https://github.com/user-attachments/assets/83ecffac-ef40-4ea2-b542-4349cd54815a)


## Local Storage

## Caching

# 4. New BD Questions

### Santiago


# 5. Summary

a. List all the features that you will deliver in this sprint (including those that you already had in Sprint 2, You should differentiate which functionalities correspond to Sprint2 , which to sprint 3 and which to sprint 4).

b. Specify what are your BQs for this sprint (You should differentiate which BQs correspond to Sprint 2, which to sprint 3 and which to sprint 4).

c. Specify what is your eventual connectivity strategy(ies).

d. Specify what is your local storage strategy(ies).

e. Specify what is your multi-threading strategy(ies).

f. Specify what is your caching strategy(ies).




# Ethics video


