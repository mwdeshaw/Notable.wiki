# Frontend Routes and Components

````
* Root
  * App
    * NavBar (on the left of the screen)
    * Main components

These routes, defined in App, will render components in main components

* /
  * Home
* /login
  * SessionForm
* /signup
  * SessionForm
* /notes
  * NoteIndex
    * NoteIndexItem 
* /notes/:noteId
  * NoteShow
* /notes/new
  * NoteForm
  */notes/:noteId/tags
    * TagForm
* /notes/:noteId/edit
  * NoteForm
  */notes/:noteId/tags
    * TagForm
* /notebooks
  * NotebookIndex
    * NotebookIndexItem
* /notebooks/notebookId
  * NotebookShow
* /notebooks/new
  * NotebookForm
* /notebooks/:notebookId/edit
  * NotebookForm



/chirps/new
ChirpForm
/chirps/:chirpId
ChirpShow
/chirps/:chirpId/edit
ChirpForm
