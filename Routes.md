# HTML
```text
GET / StaticPagesController#root
```

# API Endpoints
## users
```text
POST /api/users - sign up
```

## session
```text
POST /api/session - log in
DELETE /api/session - log out
```

## notes
```text
GET /api/notes - returns relevant notes
SHOW /api/notes/:id - returns note
POST /api/notes - creates a note
PATCH /api/notes/:id - edits a note
DELETE /api/notes/:id - removes a note
```

## notebooks
```text
GET /api/notebooks - returns relevant notebooks
GET /api/notebooks/:id - returns notebook
POST /api/notebooks - creates a notebook
PATCH /api/notebooks/:id - edits a notebook
DELETE /api/notebooks/:id - removes a notebook
```

## tags
```text
POST /api/note/:id/upvote - tag a poem
```

## favorites
```text
GET /api/favorites/:id - returns favorite link
POST /api/favorites - creates a favorite link
DELETE /api/favorites/:id - removes a favorite link
```


# Frontend Routes

## Session Pages
```text
/login
/signup
```

## HomePage
```text
/notes - view all notes
/note/new - create note
/note/:id/edit - edit note
/note/:id/delete - delete note
/notebooks - view all notebooks
/notebook/new - create a new notebook
/notebook/id - notebook show (displays notebook's notes)
/notebook/id/edit - edit notebook
/notebooks/:id/notes  - note show
/notebook/create - post new notebook 
/favorite/create - create new favorite
/favorite/delete - delete favorite
/favorites - show all favorites
/tags/create - create new tag 
/tags/:id/delete - delete tag
```