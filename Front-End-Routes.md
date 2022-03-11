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
Display list of questions
* Link to `questions/new`
* Each question links to `/questions/:id`
* Displays answer count

## `/questions/:id`
Display question, answers, and associated votes
* `/questions/:id/edit` Link to edit question
* `DELETE /answers/:id` Link to delete answers 
* `/questions/:id/answers/new` Link to new answer form

### Dynamic API Routes
* `PUT /answers/:id` Link to edit answers
* `POST/PUT/DELETE /votes/[:id]` Add, remove, change vote

## `/questions/:id/edit`
Display question edit form
* `PUT /questions/:id` Submit form, redirect to question

## `/questions/:id/answers/new`
Display new answer form
* `POST /answers` Submit form, redirect to question


## `/questions/new`
* when: logged in
Display new question form
* `POST /questions` Submit form, redirect to question
