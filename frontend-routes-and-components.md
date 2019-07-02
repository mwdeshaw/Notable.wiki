# Frontend Routes and Components

* ```Root```
  * ```App```
    * ```NavBar``` (on the left of the screen)
    * ```Main components```

These routes, defined in ```App```, will render components in ```main components```

* ```/ ```
  * ```Home```
* ```/login```
  * ```SessionForm```
* ```/signup```
  * ```SessionForm```
* ```/notebooks```
  * ```NotebookIndex```
    * ```NotebookIndexItem```
* ```/notebooks/:notebookId```
  * ```NotebookShow```
* ```/notebooks/new```
  * ```NotebookForm```
* ```/notebooks/:notebookId/edit```
  * ```NotebookForm```
* ```/notes```
  * ```NoteIndex```
    * ```NoteIndexItem```
* ```/notes/:noteId```
  * ```NoteShow```
* ```/notes/new```
  * ```NoteForm```
  * ```TagForm```
* ```/notes/:noteId/edit```
  * ```NoteForm```
  * ```TagForm```
* ```/tags```
    * ```TagSearch```