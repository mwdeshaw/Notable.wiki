# Backend Routes

## HTML
* GET / StaticPagesController#root

## users
* POST /api/users - create new user

## session
* POST /api/session - log user in
* DELETE/api/session - log user out

## notes
* POST /api/notes/:id - returns a note by id
* GET api/notes - return all notes, can be filtered by data/params/tags
* POST /api/notes - create new note
* PATCH /api/notes/:id - edit note
* DELETE /api/notes/:id - delete note

## notebooks
* GET api/notebooks - return all notebooks; can be filtered by data/params/tags
* POST /api/notebooks - create new notebook
* POST /api/notebooks/:id - returns notebook by id
* PATCH /api/notebooks/:id - edit notebook (title)
* POST /api/notebooks/:id - delete notebook

## tags
* POST /api/tags/:id - returns tag by id
* POST /api/tags - create new tag
* POST /api/tags/:id - delete tag