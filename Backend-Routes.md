# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
## users
* `GET /api/users` returns user information for displayed annotations
* `POST /api/users` sign up
## Session
* `POST /api/session` log in
* `DELETE /api/session` log out
## Tracks
* `GET /api/tracks/` - returns all tracks
* `GET /api/tracks/:id` - returns a track's lyrics and artist
## Annotations
* `GET /api/annotations/` - returns all annotations by a signed in user
* `GET /api/annotations/:id` - returns a specific annotation
* `POST /api/annotations/` - posts an annotation for a specific track
* `PATCH /api/annotations/:id` - edit an annotation
* `DELETE /api/annotations/:id` - delete an annotation
## Upvotes
* `POST /api/upvotes` - like an annotation
* `DELETE /api/upvotes/:id` - delete a like