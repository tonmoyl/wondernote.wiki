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
SHOW /api/notes/:id - returns note
POST /api/notes - creates a note
PATCH /api/notes/:id - edits a note
DELETE /api/notes/:id - removes a note
```

## notebooks
```text
SHOW /api/notebooks/:id - returns notebook
POST /api/notebooks - creates a notebook
PATCH /api/notebooks/:id - edits a notebook
DELETE /api/notebooks/:id - removes a notebook
```

## tags
```text
POST /api/note/:id/tag- tag a note
DELETE /api/note/:id/tag - delete a tag
```

## shortcuts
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
/note/:id/tags - view all tags for specific note
/notebooks - view all notebooks
/notebook/id - notebook show (displays notebook's notes)
/notebook/id/edit - edit notebook
/notebooks/:id/notes  - note show
/favorites - show all favorites
```