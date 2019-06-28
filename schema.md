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
* :user has_many :notebooks
* :user has_many :notes through: :notebooks source: :notes 
* :user has_many :shared_notebooks through: :collaborations source: :notebooks
* :user has_many :shared_notes through: :collaborations source: :notes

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
* :notebook has_many
* :notebook belongs_to :user  
* :notebook has_many :collaborators through: :collaborators source :users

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
* :note belongs_to :notebook 
* :note has_many :tags
* :note has_many :collaborators through: :collaborators source :users

## tags
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| content         | string   | not null, indexed              |
| note_id         | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

* index on title
* index on content
* note_id references notes
* :tag belongs_to :note  

## collaborators
| column name     | datatype | details               
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key          |
| user_id         | integer  | not null, indexed, foreign key |
| notebook_id     | integer  | not null, indexed, foreign key |
| note_id         | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null  
         
* user_id references users
* notebook_id references notebooks
* note_id references notes
* index on [:user_id, :notebook_id, :note_id], unique: true