# NavBar Links:

## `/users/login`	
Display login splash page when not logged in
* `/signup` Link to new user form
* Link to demo user

## `/users/signup`
Display new user form when not logged in
* `POST /users` Submit form, redirect to /questions

## `/users/logout`	
Logout user and redirect to login form

## `/users/:id`
Display user information and links to associated questions and answers
* `/users/:id/edit` Link to edit user form when on own user page

## `/search`
This is the Nav Bar search bar.
* `GET /search/?q=*` Submit search query

# Pages

## `/users/:id/edit`
Display edit user form
* `PUT /users` Submit form and redirect to user page

## `/questions`	
Display list of all questions and associated answer count if logged in. Otherwise, redirect to login.
* `questions/new` Link to new question form
* `/questions/:id` Link to question page on each question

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
Display new question form when logged in. Otherwise, redirect to login form.
* `POST /questions` Submit form, redirect to question
