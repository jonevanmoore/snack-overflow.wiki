[Google Doc](https://docs.google.com/document/d/1OdRFl0oclT2y8VAvx8-kw86prNBOnuDgqQopauL91pY/edit?usp=sharing)

## F0: User Actions

As a `user` I can `sign up` so that `I can use the site`

As a `user` I can `login` so that `I can use the site`

As a `user` I can `logout` so that `protect my account`

As a `user` I can `edit my account` so that `I can keep my profile up to date`


## F1: Questions
### Create
As a `user` I can `ask questions to the community` so that `I can gain knowledge on snacks`

Acceptance Criteria:
* There should be a nav link to a new questions page for logged-in users
  * There should not be a nav link for users that are not logged in
* There should be a form with the following fields: title, body, image_link1, image_link2, image_link3
* There should be a button to cancel the new question form
* There should be a button to create the new question
  * If the form passes validation, the question should be created and the user redirected to the question page
  * If the form does not pass validation, the question form should be pre-populated with values and error messages should be displayed
  * When image links are inserted, the images should be previewed.


### Read
As a `logged-in user` I can `see a selection of questions` so that `I can read asked questions and navigate to them`

Acceptance Criteria
* Logged-in user can see all asked questions in a single list.

### Update
As a `logged-in user that has posted a question,` I can `update my question` so that `my question can reflect new learning, clarification, or other editing`

Acceptance Criteria
* For the logged-in user to whom the question belongs, there should be an edit link on the questions page.
  * Other users should not be able to see the edit button
* The edit link should direct users to the question form with pre-filled values
* Cancel should redirect the user to the question without changing the question
* Submit changes should redirect the user to the updated question if there are no errors
  * Otherwise, should display errors above the form with pre-filled values in the form fields

### Delete
As a `logged-in user that has posted a question`, I can `delete my question` so that `my embarrassment is hidden`

Acceptance Criteria:
* The question should display a delete button for the user that is its owner
* The delete button should delete the question, all answers, all answer upvotes, and all answer downvotes
* The user should be redirected to the questions feed


## F2: Answers
### Create
As a `logged-in user` I can `answer questions` so that `I can share my valuable snack knowledge`

Acceptance Criteria
* For logged-in users, questions should be displayed with a link/button to a form to post a new answer (/questions/:questionId/answers/new)
* There should be a required field for the body text, and three optional fields for image links
* There should be create and cancel buttons
* Clicking the cancel button should redirect back to the post’s page, discarding all changes
* Clicking the submit button should validate all inputs, and if there are errors, redirect back to the create answer page with errors displayed and fields pre-filled with the submitted content
* If there are no errors, save and redirect back to the post’s page
### Read
As `anyone` I can `view answers on questions` so that `I can gain snack knowledge`

Acceptance Criteria
* Answers should be displayed on the question’s individual page beneath the question
### Update

As a `logged-in user` I can `edit answers that I posted`

Acceptance Criteria
* Edit button should only be shown to owners of answers
* Form should be pre-filled with existing answer
* Clicking the edit button should save changes and hide the form, but update the answer dynamically without changing the page
### Delete
As a `logged-in user` I can `delete answers that I posted`

Acceptance Criteria
* Delete button should only be shown to owners of answers and to the user who posted the initial question
* Clicking the delete button should bring up a modal asking the user to confirm deleting
* If confirmed, the question should be deleted and the browser is redirected back to the post’s page.

## F3: Search

A `logged-in user` can `use the 'search' bar` to `search for relevant questions and answers related to snacks`

Acceptance Criteria
* A `user` can input `text` into the search input field to `find relevant data from the title or body of a posted question`
* A `user` can press “enter” or the “magnifying glass” to submit their search query
  * A list of questions and answers that match the query is displayed


A `logged-in user` can `read` through an updated list of questions and answers to `find their relevant snack query`

Acceptance Criteria
* A `user` can scroll through the updated list to `find information`
* A `user` can click on any question post and be brought to the question post page

A `logged-in user` can `re-enter or slightly change their search input` to `find better search results`

Acceptance Criteria
* A `user` can alter their search input to tailor the search results to their needs

## F4: Upvote / Downvote
### Create
As a `user`, I can `upvote or downvote on answers given to questions` so `other users can see the feedback of the answers given`

Acceptance Criteria
* Votes are made dynamically
* Each answer given to a question has 2 arrow buttons next to it
* One arrow is for upvoting, the other for downvoting.

### Read
As `anybody`, I can `see how people voted on answers` so I `know which ones are more credible.`

Acceptance Criteria
* Every answer displays the amount of votes it has

### Update
As a `user`, I can `change my mind` with how I `vote on answers`

Acceptance Criteria
* An upvote can turn into a downvote, and vice versa

### Delete
As a `user` I can `delete my vote` to `stop engaging with the content.`

Acceptance Criteria
* There’s a button that deletes your vote


## B1: Polymorphic

As a `user` I can `upvote / downvote questions AND comments`

Acceptance Criteria
* C: User can vote on questions and comments
* R: User can see total of votes on questions and comments
* U: User can change own votes
* D: User can delete / remove own votes

## B2: Comments

As a `user` I can `CRUD comments on answers and other comments`

Acceptance Criteria
* C: User can create comments in response to answers and other comments
* R: User can see comments
* U: User can update their own comments
* D: User can delete their own comments, and all associated comments