## Contents

* Users
* Stories
* Comments


--- 

## Users

### Sign Up

_As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form modal._

* When I'm on the `/signup` modal:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form modal:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Log in

_As a registered and unauthorized user, I want to be able to log in to the website via a log-in form modal._

* When I'm on the `/login` modal:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log Out

_As a logged in user, I want to log out via an easy to find log out button on the navigation bar._

* While on any page of the site:
  * I can log out of my account and be redirected to the Medium Clone Splash Page.
    * So that I can easily log out to keep my information secure.

### Demo User

_As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` modals to allow me to visit the site as a guest without signing up or logging in._

* When I'm on either the `/signup` or `/login` modals:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

---

## Stories

### Post a Story

_As a user, I want to upload a story._

* While on any page of the site:
  * I can click on the write icon on the nav bar that will redirect me to an upload story page where I can 
      input the story title and content
  * Once I upload the story data, I can add a comment to the story I have posted


### View Stories

_As a user, I want to view my stories_

* When a I navigate to my profile I am able to see all the stories that I have published

### View a Single Story and related info about that Story

_As a user, I want to view a single story with comments that belong to that story_

* When I click on a story in the feed of all stories, I am redirected to a single story page, with information about that story and comments posted about that story.


### Update a Story I Have Posted

_As a user, I want to update a story I have posted_

* When I am on a single story page, and the story belongs to me, I am able to update the story


### Delete a Story I Have Posted

_As a user, I want to delete a story I have posted_

* When I am on a Story Detail Page, and the story belongs to me, I am able to delete the story by clicking a Delete My Story button

---

## Comments

### Post a Comment

_As a user, I want to add a comment to a story that has been uploaded by myself or by another user_

* When a I navigate to a Story Details Page for a story that was uploaded by myself or another user, I am able to add a comment in the new comment field and post that comment


### View Comments

_As a user, I want to view all comments posted to a story_

* When I navigate to a Story Detail Page, all of the existing comments for that story are rendered below the story

### Update a Comment I Have Posted

_As a user, I want to update a comment I have posted_

* When I am on a single story page with all comments rendered below that story. If a posted comment belongs to me, I am able to update that comment


### Delete A Comment

_As a user, I want to delete a comment I have posted_

* When I navigate to a Story Details Page, if a posted comment belongs to me, I am able to delete the comment

