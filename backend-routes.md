# Backend Routes

## ```HTML```
* ```GET /``` ```StaticPagesController#root```

## ```users```
* ```POST /api/users``` - create new user

## ```session```
* ```POST /api/session``` - log user in
* ```DELETE /api/session``` - log user out

## ```notebooks```
* ```GET /api/notebooks``` - return all notebooks
* ```GET /api/notebooks/:notebook_id``` - return notebook by id
* ```GET /api/notebooks/:notebook_id/notes``` - return all notes for a notebook
* ```POST /api/notebooks``` - create new notebook
* ```PATCH /api/notebooks/:notebook_id``` - edit notebook (title)
* ```DELETE /api/notebooks/:notebook_id``` - delete notebook

## ```notes```
* ```GET /api/notes``` - return all notes
* ```GET /api/notes/:note_id``` - returns note by id
* ```GET /api/notes/:note_id/tags``` - return all tags for a note
* ```POST /api//notes/:note_id/tags``` - create new tag
* ```POST /api/notes``` - create new note
* ```PATCH /api/notes/:note_id``` - edit note
* ```DELETE /api/notes/:note_id``` - delete note
* ```POST /api/notes/:note_id/tags/:tag_id``` - delete tag from post

## ```tags```
* ```GET /api/tags/tag_id``` - returns tag by id
* ```DELETE /api/tags/tag_id``` - delete tag