# User Story #1: Login

### CORE FEATURE
### PRIORITY: HIGH
### RISK: MODERATE
### STORY POINTS: 5

_As a user, I would like to login to the service to access my account._

**Sub-Stories:**
* As a new user, I would like to signup to the service.
* As a user, I would like to login to the service. 
* As a user, I would like for my confidential information to be protected.
* As a user, I would like to access my account, and post as my account.
* As a user, I would like to stay logged in to my current account until I logout.

**Task Breakdown:**
* Create a signup webpage.
  * Create text fields for usernames, emails, passwords, and security questions.
  * Store and maintain all passwords in an encrypted format.
  * Create a webpage for the new account.
* Create either a login webpage or a login dropdown menu.
  * Create text fields for emails and passwords.
  * Match encrypted inputs to the encrypted passwords in the database.
* Correctly assign user logins to their respective accounts.
* Maintain user logins through sessions, persistently.
  * Assign user logins to a user's cookies.
* Bring users back to the home page, without an account, when they logout.

**Acceptance Test:**
* Go to the signup webpage.
* Create a new account.
  * Verify that the newly-created password is properly encrypted in the database.
  * Verify that a new webpage has been created for the account.
* Logout.
  * Verify that the user returns to the home page, without an account.
* Login.
  * Verify that the user input for a password is properly encrypted.
  * Verify that the user is assigned with the correct account.
* Stop the browser session, return to the service, and verify that the user is still logged in.

***

# User Story #2: Create and Send Tweets

### CORE FEATURE
### PRIORITY: HIGH
### RISK: LOW
### STORY POINTS: 4

_As a user, I want to be able to create and post tweets for others to view._

**Sub-Stories:**
* As a user, I want to be able to click a button to create a tweet.
* As a user, I want to be able to tweet a message or a media attachment.
* As a user, I want to be able to post my tweets to my timeline.
* As a user, I want my tweets to be viewable to others.

**Task Breakdown:**
* Create a button to be able to “Tweet”.
* Create a section for the user to write the tweet. 
* Create a send button to save the tweet to a database.
* Post the tweet to the users timeline.

**Acceptance Test:**
* 333

***

# User Story #3: Search

### CORE FEATURE
### PRIORITY: HIGH
### RISK: LOW
### STORY POINTS: 3

_As a user, I want to be able to search for other users and tweets._

**Sub-Stories:**
* As a user, I want to be able to open a search bar.
* As a user, I want to be able to type words/phrases into the search bar.
* As a user, I want to be able to see users and tweets that contain the given words/phrases.

**Task Breakdown:**
* 222

**Acceptance Test:**
* 333

***

# User Story #4: Liking Tweets

### CORE FEATURE
### PRIORITY: HIGH
### RISK: LOW
### STORY POINTS: 4

_As a user I want to be able to like my tweets as well as other's tweets._

**Sub-Stories:**
* As a user I want to be able click a button to like a tweet
* As a user I want to be able to see who liked a tweets
* As a user I want to be able to unlike tweets I've already liked

**Task Breakdown:**
* 222

**Acceptance Test:**
* 333

***

# User Story #5: Following and Unfollowing other Users

### CORE FEATURE
### PRIORITY: HIGH
### RISK: LOW
### STORY POINTS: 3

_As a user I want to be able to follow other users to prioritize their tweets in my feed._

**Sub-Stories:**
* As a user I want to be able to follow another user
* As a user I want to be able to unfollow another user
* As a user I want to see my followed user's tweets in my feed
* As a user I want to see who I follow

**Task Breakdown:**
* 222

**Acceptance Test:**
* 333