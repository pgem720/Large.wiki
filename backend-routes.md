### html
GET / StaticPagesController#root

***

### users
* GET /api/users - returns the user information of writeups and for the User Search feature
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### writeups
* GET /api/writeups - returns relevant writeups (filtered by data/params)
* GET /api/writeups/:id - returns a writeup
* POST /api/writeups - creates a writeup
* PATCH /api/writeups/:id - edit a writeup
* DELETE /api/writeups/:id - remove a writeup
**likes**
* POST /api/writeups/:writeup_id/likes - like a writeup
* DELETE /api/writeups/:writeup_id/likes - unlike a writeup
**comments**
* POST /api/writeups/:writeup_id/comments - like a writeup
* DELETE /api/writeups/:writeup_id/comments - unlike a writeup