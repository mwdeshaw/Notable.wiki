# Backend Routes

## HTML
* GET / StaticPagesController#root

## users
* POST /api/users - create new user

## session
* POST /api/session - log user in
* DELETE /api/session - log user out

## notebooks
* GET /api/notebooks - return all notebooks
* GET /api/notebooks/:id - return notebook by id
* GET /api/notebooks/:id/notes - return all notes for a notebook
* POST /api/notebooks - create new notebook
* PATCH /api/notebooks/:id - edit notebook (title)
* POST /api/notebooks/:id - delete notebook

## notes
* GET /api/notes - return all notes
* GET /api/notes/:id - returns note by id
* GET /api/notes/:id/tags - return all tags for a note
* POST /api//notes/:id/tags - create new tag
* POST /api/notes - create new note
* PATCH /api/notes/:id - edit note
* DELETE /api/notes/:id - delete note
* POST /api/notes/:id/tags/:id - delete tag from post

## tags
* GET /api/tags/:id - returns tag by id
* DELETE /api/tags/:id - delete tag