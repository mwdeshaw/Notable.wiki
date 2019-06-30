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
| title            | string   | not null, indexed, unique      |
| author_id        | integer  | not null, indexed, foreign key |
| collaborator_ids | integer  | array: true, default: []       |
| created_at       | datetime | not null                       |
| updated_at       | datetime | not null                       |

* index on title, unique: true
* index on author_id
* author_id references author
* collaborator_ids stored in an array

## notes
| column name        | datatype | details               
|--------------------|----------|--------------------------------|
| id                 | integer  | not null, primary key          |
| title              | string   | not null, indexed              |
| body               | text     |                                |
| notebook_id        | integer  | not null, indexed, foreign key |
| last_updated_by_id | integer  | not null, indexed, foreign key |
| created_at         | datetime | not null                       |
| updated_at         | datetime | not null                       |

* index on title
* index on notebook_id
* notebook_id references notebook
* lastUpdatedById references user

## tags
| column name     | datatype | details               
|-----------------|----------|------------------------------------|
| id              | integer  | not null, primary key              |
| name            | string   | not null, indexed, unique          |
| note_ids        | integer  | not null, array: true, default: [] |
| created_at      | datetime | not null                           |
| updated_at      | datetime | not null                           |

* index on content
* note_ids references notes, and will be stored in an array foe easy searching