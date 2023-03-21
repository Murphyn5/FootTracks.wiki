## User Stories

### Users

#### Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

- When I'm on the /signup page:
  - I would like to be able to enter my email, username, gender, birthday, location, and preferred password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the sign-up form.
  - So that I can seamlessly access the site's functionality.

- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill forms I entered valid data into.

#### Log In

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

- When I'm on the /login page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form.
  - So that I can seamlessly access the site's functionality.

- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill forms I entered valid data into.

#### Demo User

As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

- When I'm on either the /signup or /login pages:
  - I can click on a Demo User button to log me in and allow me access as a normal user.
  - So that I can test the site's features and functionality without needing to stop and enter credentials.

#### Log Out

As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

- While on any page of the site:
  - I can log out of my account and be redirected to a page displaying recent FauxTweets.
  - So that I can easily log out to keep my information secure.

### Activities

#### Create Activities

* As a logged in user, I want to be able to post new Activities.
  * When I'm on the `/new-activity` page:
    * I can write and submit a new Activity.
      * So that I can share my activities with my friends.

#### Viewing Activities

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Activities.
  * When I'm on the `/activities` page:
    * I can view the ten most recently posted Activities.
      * So that I can read and interact with the activities of my friends.

* As a logged in _or_ logged out user, I want to be able to view a specific Activities and its associated Comments and Likes.
  * When I'm on the `/activities/:id` page:
    * I can view the content of the Activity, as well as the associated Comments and Likes.
      * So that I can read and interact with the comments of my friends, and add my own comments in the Comments.

#### Updating Activities

* As a logged in user, I want to be able to edit my Activities by clicking an Edit button associated with the Activity anywhere that Activity appears.
  * When I'm on the `/activities`, or `/users/:id/activities` pages:
    * I can click "Edit" to make permanent changes to Activities I have posted.
      * So that I can fix any errors I make in my Activities.

#### Deleting Activities

* As a logged in user, I want to be able to delete my Activities by clicking a Delete button associated with the Activity anywhere that Activity appears.
  * When I'm on the `/activities`, or `/users/:id/activities` pages:
    * I can click "Delete" to permanently delete a Activity I have posted and all associated comments.
      * So that when I realize I shouldn't have publicly posted something, I can easily remove it.
      * So that I can delete all comments associated with something that I shouldn't have publicly posted.

### Comments - CRUD

#### Leave Comments

* As a logged-in user, I want to be able to leave a comment for an activity.
  * When I'm on the `/activity/:id` or `/activities` page:
    * I can enter a comment, for the activity.
    * I can submit the comment and have it displayed on the activity page.
      * So that I can share my thoughts with others users about their activity.

#### Edit Comments

* As a logged-in user, I want to be able to edit my own comment for an activity.
  * When I'm on the `/activity/:id` or `/activities` page:
    * I can edit my own review, images, and rating for the activity.
    * I can submit the updated comment and have it displayed on the activity page.
      * So that I can correct any errors or update my opinion of the activity.

#### Delete Comments

* As a logged-in user, I want to be able to delete my own comment for an activity.
  * When I'm on the `/activity/:id` or `/activities` page:
    * I can delete my own comment for the activity.
    * The comment will no longer be displayed on the activity page.
      * So that I can remove my opinion of the activity if I change my mind or if the activity is no longer relevant.

### Likes - CRD

#### Leave Likes

* As a logged-in user, I want to be able to see which activities I have liked.
  * When I'm on the `/activity/:id` or `/activities` page:
    * I want to see a count of how many people have liked it and if I have already liked it.
      * So that I can quickly see how popular an activity is and if I have liked it.

#### Delete Likes

* As a logged-in user, I want to be able to easily undo my like if I change my mind.
  * When I'm on the `/activity/:id` or `/activities` page:
    * I want to be able to click a button to remove my like.
      * So that I can change my mind about whether I like an activity.

### Follows - CRD

#### Creating Follows

* As a user, I want to be able to follow other users on the platform so that I can keep up with their activity and interests.

  * When I click the "follow" button on a user's profile:

    * A new record is created in the "follows" table with my user ID as the "followerId" and the user's ID that I am following as the "followedId".
    * The "created_at" timestamp for the new record is set to the current time.
    * If I try to follow a user that I am already following, no new record is created.

#### Viewing Follows

* As a user, I want to be able to view a list of users I am following and users who are following me.

  * When I'm on the /users/:id/following or /users/:id/followers page:

    * I can view a list of users who are following or who are following the target user.
    * So that I can keep track of user network on the platform.

#### Delete Follows

* As a user, I want to be able to unfollow users that I am currently following.

  * When I click the "unfollow" button on a user's profile or on the /users/:id/following page:

    * The record in the "follows" table with my user ID as the "followerId" and the user's ID that I am unfollowing as the "followedId" is deleted.
    * So that I can remove users from my network if I no longer wish to follow them.

As a user, I want to be able to remove followers that are currently following me.

  * When I click the "unfollow" button on a user's profile or on the /users/:id/followers page:

    * The record in the "follows" table with my user ID as the "followedId" and the user's ID that I am removing a follow for as the "followerId" is deleted.
    * So that I can remove users from my network if I no longer wish them to follow me.

### Photos - CRD

#### Create Photos

* As a logged-in user, I want to be able to upload photos for activities I've posted.
  * When I'm on the `/activity/:id` or `/activities` page:
    * I can upload an image related to the activity.
    * The image will be displayed on the activity page, along with any relevant comments and likes.
      * So that I can share photos of the activity with other users and provide a better understanding of the activity.

#### View Photos

* As a logged-in or logged-out user, I want to be able to view photos uploaded by other users for activities.
  * When I'm on the `/activity/:id` page:
    * I can view any photos that have been uploaded for the activity by the user.
      * So that I can get a better sense of the activity or the user's experience.

#### Delete Photos

* As a logged-in user, I want to be able to delete my own photos.
  * When I'm on the `/activity/:id` page:
    * I can delete any image I have uploaded for the activity.
    * The image will no longer be displayed on the activity page.
      * So that I can remove any photos that are no longer relevant or that I no longer want to share.
