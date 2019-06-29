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
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| title           | string   | not null, indexed, unique      |
| user_id         | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

* index on title, unique: true
* index on user_id
* user_id references users

## notes
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| title           | string   | not null, indexed              |
| body            | text     |                                |
| notebook_id     | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

* index on title
* index on notebook_id
* notebook_id references notebook

## tags
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| content         | string   | not null, indexed              |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

* index on title
* index on content

## taggings
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| note_id         | integer  | not null, indexed              |
| tag_id          | integer  | not null, indexed              |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

* join table
* index on [:note_id, :tag_id], unique: true
* note_id references notes
* tag_id references tags

## collaborators
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| user_id         | integer  | not null, indexed, foreign key |
| notebook_id     | integer  | not null, indexed, foreign key |
| note_id         | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

* join table
* user_id references users
* notebook_id references notebooks
* note_id references notes
* index on [:user_id, :notebook_id, :note_id], unique: true