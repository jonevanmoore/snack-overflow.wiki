This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Upvotes / Downvotes

A logged in user may upvote or downvote answers without causing a redirect or refresh 

* `POST /answers/:id/upvotes`
* `POST /answers/:id/downvotes`
* `POST /votes` -> body: `{ type: (upvote | downvote), answer_id: id }`

A logged in user may cancel their upvote or downvote without causing a redirect or refresh

* `DELETE /upvotes/:id`
* `DELETE /downvotes/:id`
* `DELETE /votes`

## Editing Answers

A logged in user may edit their answer without causing a redirect or refresh

* `PUT /answers/:id`
