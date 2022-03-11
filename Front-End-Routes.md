# NavBar Links:

## `/users/login`	
* when: not logged in
* Splash Page: login form, links to /signup and demo user

## `/users/signup 	`
* when: not logged in
* Form to create account
  * Route: `POST /users`, redirects to /questions

## `/users/logout`	
* when: logged in

## `/users/:id`
* when: logged in
* User page, display user information
* Link to `/users/:id/edit`
  * Edit User Form
  * Route: `PUT /users`
* Links to associated questions, answers

## `/search`
* Route: `GET /search/?q=*`, redirects to `/search?q=*`

# Pages

## `/questions`	
* if logged in: home
* if not logged in: redirect to `/login`
* Questions page, display list of questions
* Link to `questions/new`
* Each question links to `/questions/:id`
* Displays answer count

## `/questions/:id`
* Display question
* Display answers and associated votes
* Link to edit question: `/questions/:id/edit`
* Link to delete answers `DELETE /answers/:id`
* Link to `/questions/:id/answers/new`
* Displays answer count

### Dynamic API Routes
* Link to edit answers: DYNAMIC ROUTE `PUT /answers/:id`
* Vote controls DYNAMIC ROUTE `POST/PUT/DELETE /votes/[:id]`

## `/questions/:id/edit`
* Displays question edit form
* Route `PUT /questions/:id`

## `/questions/:id/answers/new`
* Display a form for a new answer
  * `POST /answers`, redirect to question


## `/questions/new`
* when: logged in
* Form for new question
  * `POST /questions`
