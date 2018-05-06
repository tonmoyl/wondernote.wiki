# HTML
```javascript
GET / StaticPagesController#root
```

# API Endpoints
## users
```javascript
POST /api/users - sign up
```

## session
```javascript
POST /api/session - log in
DELETE /api/session - log out
```

## notes
```javascript
GET /api/notes - returns relevant notes
GET /api/notes/:id - returns note
POST /api/notes - creates a note
PATCH /api/notes/:id - edits a note
DELETE /api/notes/:id - removes a note
```

## notebooks
```javascript
GET /api/notebooks - returns relevant notebooks
GET /api/notebooks/:id - returns notebook
POST /api/notebooks - creates a notebook
PATCH /api/notebooks/:id - edits a notebook
DELETE /api/notebooks/:id - removes a notebook
```

## tags
```javascript
POST /api/note/:id/upvote - tag a poem
```

## favorites
```javascript
GET /api/favorites/:id - returns favorite link
POST /api/favorites - creates a favorite link
DELETE /api/favorites/:id - removes a favorite link
```


# Frontend Routes

## Session Pages
```javascript
/login
/signup
```

## HomePage
```javascript
/note/:user_id - note show
/note/new - create note
/note/:id/edit - edit note
/note/:id/delete - delete note
/notebook/new - create a new notebook
/notebook/id - notebook show
/notebook/id/edit - edit notes in notebook
/notebook/create - post new notebook 
/favorite/create - create new favorite
/favorite/delete - delete favorite
```