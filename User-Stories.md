## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## 1. Shortlists
### Create Shortlists
* As a logged in user, I want to be able to create new shortlists by performing a search based on the parameters of a job opportunity.
    * When I'm on the `/shortlists/new` page:
        * I can search my circle to generate a new list and save it
            * So I can easily identify and keep track of my peers that are available for the job

### Viewing Shortlists
* As a logged in user, I want to view a list of my collections of shortlists
    * When I'm on the `/shortlists` page:
        * I can view the titles of my most recently created shortlists
            *  So I can refer to them to contact my peers about job opportunities

* As a logged in user, I want to be able to view a specific Shortlist and comments from users associated with that shortlist.
    * When I'm on the `/shortlists/:id` page:
        * I can view the members of the shortlists, as well as their comments about the specific job opportunity
        * So I can interact with each member by reading and responding to their comments with comments of my own

### Updating Shortlists

* As a logged in user, I want to be able to update my Shortlists by clicking an Edit button associated with the Shortlist anywhere that Shortlist appears.
    * When I'm on the `/shortlists` or `shortlists/:id` page:
        * I can click "Edit" to add or remove members from the Shortlist.
        * So I can refine the list of members that best match the job opportunity.

### Deleting Shortlists

* As a logged in user, I want to be able to delete my Shortlists by clicking a Delete button associated with the Shortlist anywhere that Shortlist appears
    * When I'm on the `/shortlists` or `shortlists/:id` page:
    * I can click "Delete" to permanently delete a Shortlist I have created
        * So when that Shortlist is no longer useful it doesn't clutter my collection

## 2. Comments

### Create Comments

* As a logged in user, I want to be able to post new comments on Shortlist threads with members of my Shortlists.
    * When I'm on the `/shortlists/:id/users/:id/comments` page:
        * I should be able to click a "Comment" button next to a member's name
        * I can write and submit a new comment on a Shortlist to a specific member
        * So that I can share my comments with specific members of the Shortlist

### Viewing Comments

* As a logged in user, I want to be able to view a selection of the most recent comments on a Shortlist from each member.
    * When I'm on the `/shortlists/:id/users/:id/comments` page:
        * I can view the two most recently posted comments from myself and the specific member
        * So that I can read and interact with the thoughts of the member

### Editing Comments

* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment.
    * When I'm on the `/shortlists/:id/users/:id/comments` page:
        * I can click "Edit" to make permanent changes to comments that I have posted
            * So I can fix any errors I make in my comments

### Deleting Comments

* As a logged in user, I want to be able to delete comments by clicking a Delete button associated with the comment.
    * When I'm on the `/shortlists/:id/users/:id/comments` page:
        * I can click "Delete" to permanently delete a comment I have posted.
        * So I can easily remove errors or unproductive information from the comment thread