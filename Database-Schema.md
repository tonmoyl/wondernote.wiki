# Schema Information

Included for all tables:
* Timestamps
* id is primary key and is indexed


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
|    author_id     | integer   | not null, indexed         |
|      title       |  string   | not null                  |
|        body      |   text    | not null                  |
|   notebook_id    | integer   | not null, indexed         |

## notebooks
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|    author_id     |  integer  | not null                  |
|       title      |  string   | not null                  |

## tags
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|     user_id      |  integer  | not null, indexed         |
|       name       |  string   | not null                  |
|     note_id      |  integer  | not null                  |

## favorites
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|     user_id      |  integer  | not null, indexed         |
|     note_id      |  integer  | not null, indexed         |

## alarms
|   column name    | data type |           details         |
| ---------------- | --------- | ------------------------- |
|        id        |  integer  | not null, primary key     |
|      title       |  string   | not null, indexed         |
|       due        |  datetime | not null                  |
|     user_id      |  integer  | not null                  |
|     note_id      |  integer  | not null                  |