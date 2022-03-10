[Google Doc](https://docs.google.com/document/d/1OdRFl0oclT2y8VAvx8-kw86prNBOnuDgqQopauL91pY/edit?usp=sharing)

## F1: Questions
### Create
* As a `user` I can `ask questions to the community` so that `I can gain knowledge on snacks`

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
* As a `logged-in user` I can `see a selection of questions` so that `I can read asked questions and navigate to them`

Acceptance Criteria
* Logged-in user can see asked questions in a list. — all of them? number of questions? modifiable?
* Logged-in user can see number of answers in a list?
* Logged-in user can navigate to the next page of questions?

### Update
* As a `logged-in user that has posted a question,` I can `update my question` so that `my question can reflect new learning, clarification, or other editing`

Acceptance Criteria
* For the logged-in user to whom the question belongs, there should be an edit link on the questions page.
  * Other users should not be able to see the edit button
* The edit link should direct users to the question form with pre-filled values
* Cancel should redirect the user to the question without changing the question
* Submit changes should redirect the user to the updated question if there are no errors
  * Otherwise, should display errors above the form with pre-filled values in the form fields

### Delete
As a `logged-in user that has posted a question`, I can `delete my question` so that `my embarrassment is hidden`
* I am actually not sure that a user should be able to delete a question. Alternatively,

As an `administrator`, I can `delete user questions` so that `the terms of use are upheld`

Acceptance Criteria:

* 


## F2: Answers
### Create
* As a `logged-in user` I can `answer questions` so that `I can share my valuable snack knowledge`
  * Questions should be displayed with a link/button to a form to post a new answer (/questions/:questionId/answers/new)
### Read
As `anyone` I can `view answers on questions` so that `I can gain snack knowledge`
### Update
As a `logged-in user` I can `edit answers that I posted`
Edit button should only be shown to owners of answers
Form should be pre-filled with existing answer
### Delete
As a `logged-in user` I can `delete answers that I posted`
Delete button should only be shown to owners of answers (maybe also to the user who posted the initial question?)
Clicking the delete button should bring up a modal asking the user to confirm deleting
If confirmed, question should be deleted dynamically and the browser stays on the same page


## F3: Search
### Create
* A `logged-in user` can use the `search` bar to `search for relevant questions and answers related to snacks`
  *A `user` can input `text data` into the search input field to `find relevant data from the title or body of a posted question`
  *A `user` can click a `search` button or icon to `search the web page`
  *A 
### Read
*A `logged-in user` can `read` through an updated list of questions and answers to `find their relevant snack query`
  *A `user` can scroll through the updated list to `find information`
  *A `user` can click on any question post and be brought to the question post page
### Update
*A `logged-in user` can re-enter or slightly change their 
  *A `user` 
### Delete
*
  *

## F4: Upvote / Downvote
### Create
* As a `user`, I can `upvote or downvote on answers given to questions` so `other users can see the feedback of the answers given`
  * Each answer given to a question has 2 arrow buttons next to it
  * One arrow is for upvoting, the other for downvoting

### Read
* As a `user`, I can `see how people voted on answers` so I `know which ones are more credible.`
  * Every answer displays the amount of votes it has

### Update
* As a `user`, I can `change my mind` with how I `vote on answers`
  * An upvote can turn into a downvote, and vice versa

### Delete
* As a `user` I can `delete my vote` to `stop engaging with the content.`
  * There’s a button that deletes your vote



## B1: Polymorphic


## B2: Comments

