# Schema Information

## users
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        | integer   | not null, primary key     |
|    username      |  string   | not null, indexed, unique |
| password_digest  |  string   | not null                  |
|   session_token  |  string   | not null, indexed, unique |

## notes
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        | integer   | not null, primary key     |
|     user_id      | integer   | not null, indexed, unique |
|        name      |  string   | not null                  |
|        body      |   text    | not null                  |

## notebooks
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|     user_id      |  integer  | not null                  |
|        name      |  string   | not null                  |

## tags
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|     user_id      |  integer  | not null, indexed         |
|        name      |  string   | not null                  |
|     note_id      |  integer  | not null                  |

## favorites
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|     user_id      |  integer  | not null, indexed         |
|     note_id      |  integer  | not null, indexed         |