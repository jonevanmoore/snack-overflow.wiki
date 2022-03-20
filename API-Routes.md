[Google Doc](https://docs.google.com/document/d/1OdRFl0oclT2y8VAvx8-kw86prNBOnuDgqQopauL91pY/edit?usp=sharing)


This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Upvotes / Downvotes

STATE: NO UPVOTE OR DOWNVOTE. BOTH BUTTONS POST.

A logged in user may upvote or downvote answers without causing a redirect or refresh 

* `POST /votes`

body: `{ value: (-1 | 0 | 1), answer_id: id }`

STATE: EITHER UPVOTE OR DOWNVOTE: ACTIVE VOTE: `DELETE`, INACTIVE VOTE: `PUT`

A logged in user may cancel their upvote or downvote without causing a redirect or refresh

* `POST /votes/:id`
* This route doesn't actually delete the vote, but sets its value to 0.

A logged in user may change their upvote or downvote without causing a redirect or refresh

* `POST /votes/:id`

## Editing Answers

A logged in user may edit their answer without causing a redirect or refresh

* `PUT /answers/:id`
