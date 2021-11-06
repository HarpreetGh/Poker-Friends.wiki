# Wiki Tab
**Poker-Friends --- CSCI 152 Spring 2021 Project**

**1. Introduction**

       1.1 Purpose

       1.2 Scope

       1.3 Overview

**2. Description**

       2.1 Product Components
       
               2.1.1 The Client
       
               2.1.2 The Server
       
               2.1.3 The Database

       2.2 Users

**3. Requirements**

       3.1 UI Requirements

       3.2 Functional Requirements

       3.3 Non-Functional Requirements

**4. Prioritization**

**5. Update**

**6. Diagrams**

**7. Test Cases**

-----------------------------------------------------------------------

# **1. INTRODUCTION**
-------------------

## **1.1 Purpose**

Poker-Friends (or PF for short) is a mobile application that allows users to play Poker Texas Hold 'Em with friends and other players.
This wiki is a complete collection of requirements for the development of Poker-Friends. 
These requirements help in the development of the application by giving an outline of the 
priorities to be taken during different stages of development.

## **1.2 Scope**

Poker-Friends will be an mobile game application that allows players/users to play Poker (Texas Hold 'Em rules) with others.
We want our mobile application to be aesthetically pleasing, easy to use, and overall fun in order to enhance the experience. 

The user will need to have access to an account in order to play. Username, password, and email required.
Users can create or join a game of Poker. This can be done through the friends list or the list of available games.
It should be noted that there is no actual real life transactions/betting of money involved. Only in-game currency or chips are used. 

## **1.3 Overview**

Poker-Friends will be comprised of several technologies in a full stack setting. 
Those technologies being React Native and Firebase (along with its subsidiaries).
Using these technologies, we will fully create our game, with all features listed in the Scope section (1.2).
We go into further details in the next section - Description.

# **2. DESCRIPTION**

***



## **2.1 Product Components**

This is the basic layout of how users on PF will interact with the database (for friends list, leaderboard, and games).


![](https://github.com/CSCI-152/Poker-Friends/blob/b8b6d61021c99326f60617ac0fac3b7d48f69b94/GitHub%20Images/Server.png)

## **2.1.1 The Client**

The client is the mobile app game we created. This will be responsible for allowing users to
access features - playing Poker - on the app which will only be available after they have logged in.
The ability to access these features is done by a user interface which is implemented using
React Native (Javascript library). This will help our app development process become faster and easier, while creating an visually appealing app for users. All data processing and handling is done by the client, including the games the user may play.

## **2.1.2 The Server**

Firebase's suite of tools including Authentication, Realtime Database, Firestore, Storage act as the back bone for the client-side. The mobile application sends user credentials to Firebase Authentication for verification. Afterwards, the user can access the Realtime Database of Firebase to check their data such as friends, statistics, and as well as creating and joining games. All the game data is stored on Realtime Database that the player of the game can access and manipulate it. The user stores their avatar on Firebase Storage, and can be fetched by other players.

## **2.1.3 The Database**

Firebase Realtime Database is used for data that is quickly needed and changes frequently. Thus, some user information and game data is stored there. Firebase Realtime Database is optimal using flattened data structures making some duplicate data necessary for listing public games and storing the data of the public game. Each subsection of the Realtime database has differing security rules to allow users to manipulate their own data only and not others. All data on Realtime Database requires the user to be authenticated.

Firebase Firestore is used for chat, admins and developers can reference any chat logs in the future for vulgarity and other indecent behavior.


### **Example Storage of user account & game information in Firebase Realtime Database:**

![](https://github.com/CSCI-152/Poker-Friends/blob/b8b6d61021c99326f60617ac0fac3b7d48f69b94/GitHub%20Images/User%20Data.png)


![](https://github.com/CSCI-152/Poker-Friends/blob/b8b6d61021c99326f60617ac0fac3b7d48f69b94/GitHub%20Images/Game%20Data.png)

![](https://github.com/CSCI-152/Poker-Friends/blob/b8b6d61021c99326f60617ac0fac3b7d48f69b94/GitHub%20Images/Game%20Data%20Subarray.png)
![](https://github.com/CSCI-152/Poker-Friends/blob/b8b6d61021c99326f60617ac0fac3b7d48f69b94/GitHub%20Images/Games.png)

### **Example User Account Registration and Login:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/4418fd0261c3229c93cc2254336e63abcecc21e7/GitHub%20Images/PF%20Sign%20Page.png)

### **Example Homepage with Notification:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/4418fd0261c3229c93cc2254336e63abcecc21e7/GitHub%20Images/PF%20Notification%20Views.png)

### **Example Account Settings:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/4418fd0261c3229c93cc2254336e63abcecc21e7/GitHub%20Images/PF%20Account%20Changes.png)

### **Example Leaderboard and Account Statistics:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/4418fd0261c3229c93cc2254336e63abcecc21e7/GitHub%20Images/PF%20Stats.png)

### **Example Friends:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/4418fd0261c3229c93cc2254336e63abcecc21e7/GitHub%20Images/PF%20Friends.png)

### **Example Create and Join Game:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/4418fd0261c3229c93cc2254336e63abcecc21e7/GitHub%20Images/PF%20CreateJoin%20Game.png)

### **Example Game Screen:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/cae43d95d04083e8466f32fa4e46f77651ad33a5/GitHub%20Images/PF%20Game.png)

### **Example Game Chat Room:**

![](https://github.com/HarpreetGh/Poker-Friends/blob/cae43d95d04083e8466f32fa4e46f77651ad33a5/GitHub%20Images/PF%20Chat.png)

## **2.2 Users**

The PF app will have users. The users have functionality 
that is provided through the client/app. Some examples include creating an account,
logging in, creating a game, joining a game, chatting in the game, playing the game, viewing account statistics, and changing/editing account information such as the username and password along with resetting the password.

# **3. Requirements**
-------------------

## 3.1 UI Requirements Landing, Login, Join Game, Poker Game, Account Statistics, Leaderboard screens, etc.

### ID: UIR1 Landing Screen
* Description: This is the landing screen of the app when it starts up, it contains a button for rules and going to either login or sign up.
* Rationale: The app needs a place to start somewhere and this is it.
* Dependency: N/A

### ID: UIR2 Rules Screen/Pop-Up
* Description: A basic outline of how Poker Texas Hold Em is played - contains additional information via hyperlink.
* Rationale: For new players or users to get an understanding of the game before playing.
* Dependency: N/A

### ID: UIR3 Sign Up Screen
* Description: A screen containing 3 forms to sign up: username, email, and password.
* Rationale: For new users to be able to use the app and sign in to play.
* Dependency: UIR1

### ID: UIR4 Login Screen
* Description: A screen containing forms to login with an email and password. It also contains buttons to the forgot password and sign up screen.
* Rationale: For users to be able to login and play after signing up.
* Dependency: UIR1

### ID: UIR5 Home Screen
* Description: A screen containing several buttons to other places on the app. On screen information and buttons includes joining or continuing a game, creating a game, chip balance, rules, account stats, friends, account settings, leaderboard and a log out button.
* Rationale: For users to navigate through the app and access different screens.
* Dependency: UIR4

### ID: UIR6 Account Statistics Screen
* Description: A screen containing a user's information: wins, losses, win loss ratio, games played, current chip balance, life time earnings, life time losses.
* Rationale: For the user to be able to check the history their account in terms of games.
* Dependency: UIR5

### ID: UIR7 Friends List Screen
* Description: A screen containing information regarding friends. They can find friends via email, see friend requests, and who is on their friends list.
* Rationale: For the user to be able to see their friends and add them.
* Dependency: UIR5

### ID: UIR8 Account Settings Screen
* Description: A screen containing information to screens of password reset, change username, change email, change avatar and delete the account.
* Rationale: For the user to be able to do changes regarding their account.
* Dependency: UIR5

### ID: UIR9 Password Reset Screen
* Description: A screen containing a form requiring the email signed up with to reset the password.
* Rationale: For the user to be able to reset their password.
* Dependency: UIR8

### ID: UIR10 Change Username Screen
* Description: A screen containing a form requiring the newly desired username to change their username to that.
* Rationale: For the user to be able to change their username.
* Dependency: UIR8

### ID: UIR11 Change Email Screen
* Description: A screen containing a form requiring the newly desired email to change their email to that.
* Rationale: For the user to be able to do change their email.
* Dependency: UIR8

### ID: UIR12 Delete Account Screen
* Description: A screen containing a yes or no button prompt if they wish to delete their account.
* Rationale: For the user to be able to delete their account.
* Dependency: UIR8

### ID: UIR13 Create Game Screen
* Description: A screen containing required information to create a new game of Poker: the game name, a slider for the buy-in of chips, and the option for either a public or private game.
* Rationale: For the user to be able to create a game of Poker and have others join in on it.
* Dependency: UIR5

### ID: UIR14 Join Game Screen
* Description: A screen containing a list of available games to join.
* Rationale: For the user to be able to join a game of Poker.
* Dependency: UIR5

### ID: UIR15 Poker Game Screen
* Description: The Poker Texas Hold Em game screen. It contains buttons for raise, check/call, fold. The user's hand, the board, current chip balance in the game, the current pot, big and small blinds, other players' names or avatars (up to 4 including the player themself), and the button to bring up chat and exit the game are also present. Raise contains a pop-up slider for the amount desired to raise. If Fold is pressed the buttons or actions will be greyed out. The exit game button contains a pop-up prompting if they wish to cancel, go back to the home screen, or completely leave the game.
* Rationale: For the user to be able to play a game of Poker.
* Dependency: UIR13 UIR14

### ID: UIR16 Poker Game Chat Screen
* Description: A chat window screen containing other players' chat messages and a form to enter your message along with a button to exit.
* Rationale: For the user to be able to talk to other players during the game.
* Dependency: UIR15

### ID: UIR17 Leaderboard Screen
* Description: A screen containing all players with their chips, wins, chips won, and chips lost sorted from ascending to descending top to bottom. There are filters to sort by said characteristics.
* Rationale: For the user to be able to view other players and themselves stats.
* Dependency: UIR5

### ID: UIR18 Change Avatar Screen
* Description: A screen containing a button to upload a user's own picture for their avatar or profile picture to be displayed in the game and account settings screens.
* Rationale: For the user to be able to change their avatar.
* Dependency: UIR8

### ID: UIR19 Notifications
* Description: A small pop up menu that give users alerts of new friend requests, daily login bonuses, as well as balance changes after a game.
* Rationale: For the user to be able stay up to date with updates to their account.

### ID: UIR20 Poker Game Timer
* Description: A timer is displayed to show how long a player has to make a move, and whose turn it is.
* Rationale: This inform users of whose turn it is, and how long they have to make a move
* Dependency: UIR15

## 3.2 Functional Requirements

### ID: FR1 Launch and Run Poker-Friends App
* Description: A user should be able to launch and run the app using their mobile device such as a phone.
* Rationale: For the user to able to use Poker-Friends.
* Dependency: N/A

### ID: FR2 View Landing Screen
* Description: When the app starts the user can either go to login or sign up screens.
* Rationale: For the user to be able to get started on the app.
* Dependency: FR1

### ID: FR3 View Rules Screen/Pop-Up
* Description: The user can view basic rules of Poker Texas Hold Em with a link to additional information. This can be done through the landing screen and the home screen.
* Rationale: For the user to get a basic understanding of the game and more information if they wish.
* Dependency: FR2 and FR6

### ID: FR4 Sign Up 
* Description: The user is required a email, username, and password to register on this screen in order to access the rest of the app.
* Rationale: For the user to be able to sign up to use the app completely.
* Dependency: FR2 

### ID: FR5 Login
* Description: The user is required to input their email and password they signed up with on the sign up screen to get into the rest of the app.
* Rationale: For the user to be able to use the app completely.
* Dependency: FR2 FR4

### ID: FR6 View Home Screen
* Description: A home screen for the user to be able to access multiple functions of the app including: joining or continuing a game, creating a game, viewing chip balance, rules, account stats, friends, account setting functions, leaderboard and log out.
* Rationale: For the user to be able to access different functions of the app.
* Dependency: FR5

### ID: FR7 View Account Stats
* Description: The user can see information regarding their account in terms of Poker games: wins, losses, win loss ratio, games played, current chip balance, life time earnings, life time losses.
* Rationale: For the user to see their account history.
* Dependency: FR6

### ID: FR8 Access and Manipulate Friends List
* Description: The user can do functions regarding friends: adding them via email, viewing who is on their friends list, and see friend requests, removing friends, and joining private games of their friends.
* Rationale: For the user to link up with their friends on the app and potential new friends.
* Dependency: FR6

### ID: FR9 View Account Settings
* Description: The user can access this the account settings to do specific functions related to their account such as: password reset, change username, change email, change avatar and delete account on their respective screens.
* Rationale: For the user to change certain information regarding their own account.
* Dependency: FR6

### ID: FR10 Reset Password
* Description: The user can reset their password via email.
* Rationale: For the user to be able to reset their password for whatever reason.
* Dependency: FR9

### ID: FR11 Change Username
* Description: The user can change their username to a new one.
* Rationale: For the user to be able to change their username to something else other than their current username.
* Dependency: FR9

### ID: FR12 Change Email
* Description: The user can change their email to a new one.
* Rationale: For the user to be able to change their username to something else other than their current email.
* Dependency: FR9

### ID: FR13 Delete Account
* Description: The user can choose to delete their account.
* Rationale: For the user to be able to delete their account if they wish to do so.
* Dependency: FR9

### ID: FR14 Create Game
* Description: The user can create a game with a name, buy-in, and either public or private availability.
* Rationale: For the user to start a new game of Poker and play.
* Dependency: FR6

### ID: FR15 Join Game
* Description: The user can join a game from a list of available and created games.
* Rationale: For the user to join a game of Poker and play.
* Dependency: FR6 FR14

### ID: FR16 Play Poker
* Description: The user can play Poker with Texas Hold Em rules with other players. They have the option to raise, check/call, or fold based on their hand and the board moving through phases or turns of the game such as the flop, turn, and river. The game also must properly evaluate which player is the winner. They can also chat and leave the game either going back to the home screen or completely leaving the game. A minimum of two players are required to start a game of Poker with a max of up to 4 players.
* Rationale: For the user to be able to play Poker.
* Dependency: FR14 FR15

### ID: FR17 Chat in Poker Game
* Description: The user can chat to other players - viewing what other players sent and sending their own messages.
* Rationale: For the players to be able to communicate with each other.
* Dependency: FR16

### ID: FR18 View Leaderboard
* Description: The user can view stats of chips, wins, chips won, and chips lost in terms of ranking (ascending to descending). This can be filtered with buttons on the top for their respective characteristics.
* Rationale: For the user to be able to view stats regarding others and themselves.
* Dependency: FR6

### ID: FR19 Change Avatar
* Description: The user can change their avatar or profile picture by uploading their own image from their device file system.
* Rationale: For the user to be able to change their avatar.
* Dependency: FR9

### ID: FR19 Notification Center
* Description: The user can see the number of notifications they have, and if they have any new notifications. User can also remove individual notification or leave them be for future reference. Use can also decide to remove all notification in a single press. 
* Rationale: For the user to be up to date with their accounts, and reference past events.
* Dependency: FR6

### ID: FR20 Poker Game Time Out
* Description: Players that do not make a move within 45 seconds automatically fold, to allow other players to continue playing. If the player continues to not make a move within 45 seconds a prompt appears to ask if user is still there, and removes them from the game. 
* Rationale: For players not having to wait excessive amounts of time, and avoid stalling games when a player leaves their device.
* Dependency: FR16

## 3.3 Non-Functional Requirements

### **3.3.1 Response UI:**
* Description: User interaction such as touches and presses to buttons along with entries to forms should no longer take more than 3 seconds more or less.
* Rationale: For the user to have a comfortable and responsive user experience overall. Additionally, the responsive feedback will let them know the client is not bugged or broken.

### **3.3.2 Network/Database Connectivity:**
* Description: All functions and interactions involving the database should take no longer than 5 seconds more or less to respond back and forth along with requests.
* Rationale: For the database to not be unresponsive and prevent flooding or the slow down of database requests and responses.

### **3.3.3 Account Security:**
* Description: Passwords are securely provided and stored by Firebase Authentication with users unable to access or view it.
* Rationale: For the security of user accounts, they should not be breached since there are layers of security provided by Firebase.


# 4. Prioritization
-------------------
The order of priority for Poker-Friends starts with establishing a functional landing page and several other screens, this 
means having a properly laid out design for the app. Screens included are: login, register, landing, account settings, friends, rules, and the game itself. Alongside the development of the app screens is the database. The database will be designed to hold both users and games information and displayed or sent to the client/front-end portion of Poker-Friends.

The next item in the list of priorities for PF will be the game itself (including visuals and logic). This includes all the functionality of playing Poker Texas Hold 'Em: blinds, betting, raising, calling, folding, leaving and joining the game, etc. Additionality, the ability to have more than one player in the game and the chatting feature are to be done too.

# 5. Update
New October updates bring new features, and fixes that were not originally able to be fit into our time table. New features are FR19 Notifications, FR20 Poker Game Time Out, and correctly determining the winner or winners of a poker a game and splitting the pot if necessary. Significant UI updates to many aspects of the app allow the app to work on iOS flawlessly, as well as finish incomplete URI such as UIR7 Friends List, UIR14 Join Game, and new URI20 Poker Game Timer.    

# 6. Diagrams
-------------------
### Use Case Diagram
![](https://github.com/HarpreetGh/Poker-Friends/blob/019091f4e940cd6776d3785e43db8e3a58734ec1/Poker-Friends%20Use%20Case%20Diagram.png)

### Sequence Diagram: Using App 
![](https://github.com/HarpreetGh/Poker-Friends/blob/70dbb292a02cf2c4d2ad6ca3b2309a07d8e1a6c4/Poker-Friends%20Sequence%20Diagram.png)

### Sequence Diagram: Playing Poker 
![](https://github.com/HarpreetGh/Poker-Friends/blob/045ee640335b07747607e69e2a01897a322fb00f/Poker-Friends%20Game%20Sequence%20Diagram.png)

### Wireframes
![](https://github.com/HarpreetGh/Poker-Friends/blob/70dbb292a02cf2c4d2ad6ca3b2309a07d8e1a6c4/Poker-Friends%20Wireframe.png)

# 7. Test Cases
-------------------
### **Example Snippets of Test Cases** 
![](https://github.com/CSCI-152/Poker-Friends/blob/84d6d4aed0044c11d2e090efc625be31f3097944/GitHub%20Images/Test%20Cases%201.png)
![](https://github.com/CSCI-152/Poker-Friends/blob/84d6d4aed0044c11d2e090efc625be31f3097944/GitHub%20Images/Test%20Cases%202.png)
![](https://github.com/CSCI-152/Poker-Friends/blob/84d6d4aed0044c11d2e090efc625be31f3097944/GitHub%20Images/Test%20Cases%203.png)
![](https://github.com/CSCI-152/Poker-Friends/blob/84d6d4aed0044c11d2e090efc625be31f3097944/GitHub%20Images/Test%20Cases%204.png)