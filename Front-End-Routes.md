Base level is navbar, home route when logged in is /questions

`/users/login`		condition: not logged in
* Splash Page: login form, links to /signup and demo user?

`/users/signup 	`	condition: not logged in
* Form to create account
* Route: POST /users, redirects to /questions

`/users/logout`		condition: logged in

`/users/:id`		condition: logged in
* User page, display user information
* Links to associated questions, answers

`/search`
* Route: POST /search, redirects to /search?*

`/questions`		if logged in: home, if not logged in: login
* Questions page, display list of questions
* Link to `questions/new`
* Each question links to `/questions/:id`
  * Display question
  * Display answers and associated votes
  * Vote controls
  * Link to edit answers: DYNAMIC ROUTE
  * Link to delete answers
  * Link to `/questions/:id/answers/new`
    * Display a form for a new answer
    * POST to `/answers`, redirect to question
* Display answer count

`/questions/new`	condition: logged in
* Form for new question

