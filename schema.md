# Database Schema

## users
| column name     | datatype | details               
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| email           | string   | not null, indexed, unique |
| session_token   | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

* index on email, unique: true
* index on session_token, unique: true

## notebooks
| column name      | datatype | details               
|------------------|----------|--------------------------------|
| id               | integer  | not null, primary key          |
| title            | string   | not null                       |
| author_id        | integer  | not null, foreign key          |
| created_at       | datetime | not null                       |
| updated_at       | datetime | not null                       |

* author_id references author
* index on ["author_id", "title"], unique: true


## notes
| column name        | datatype | details               
|--------------------|----------|--------------------------------|
| id                 | integer  | not null, primary key          |
| title              | string   | not null, indexed              |
| body               | text     |                                |
| notebook_id        | integer  | not null, indexed, foreign key |
| author_id          | integer  | not null, indexed, foreign key |
| created_at         | datetime | not null                       |
| updated_at         | datetime | not null                       |

* index on title
* index on notebook_id
* notebook_id references notebook
* author_id references user

## collaborators
| column name     | datatype | details               
|-----------------|----------|------------------------------------|
| id              | integer  | not null, primary key              |
| notebook_id     | integer  | not null, foreign key, indexed     |
| user_id         | integer  | not null, foreign key, indexed     |
| created_at      | datetime | not null                           |
| updated_at      | datetime | not null                           |

* indexes on notebook_id and user_id, which reference notebooks and users respectively

## tags
| column name     | datatype | details               
|-----------------|----------|------------------------------------|
| id              | integer  | not null, primary key              |
| name            | string   | not null, indexed, unique          |
| created_at      | datetime | not null                           |
| updated_at      | datetime | not null                           |

* index on name

## tagged_notes
| column name     | datatype | details               
|-----------------|----------|------------------------------------|
| id              | integer  | not null, primary key              |
| tag_id          | integer  | not null, indexed, foreign key     |
| note_id         | integer  | not null, indexed, foreign key     |
| created_at      | datetime | not null                           |
| updated_at      | datetime | not null                           |

* indexes on tag_id and note_id, which refer to tags and notes respectively