# Users


| Column Name | Data Type |         Details           |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on email, unique: true
* has_many notes
* has_many notebooks

# Notes

| Column Name | Data Type |            Details             |
|-------------|-----------|---------------------------     |
| id          | integer   | not null, primary key          |
| title       | string    | optional                       |
| body        | text      | optional                       |
| user_id     | integer   | not null, indexed, foreign key |
| note_type   | integer   | not null, indexed, foreign key |
| tag_type    | integer   | indexed, foreign key           |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on note_type
* index on tag_type (may be null; tag not required)
* index on user_id
* has_one one user
* has_one notebook
* has_many tags
* has_one trash

# Notebooks

| Column Name | Data Type |            Details             |
|-------------|-----------|---------------------------     |
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| note_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on name, unique: true
* index on note_id
* has_many notes
* has_one user

# Tags

| Column Name | Data Type |         Details           |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null, unique          |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* has_many notes
* unique: true (title)

# Trash

| Column Name | Data Type |         Details           |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| note_id     | integer   | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on note_id
* has_one note

# Search / Filters

### No database storage utilized

* Searches through all user notes across all notebooks by attribute values.
* Filter by attribute keys, tag title, notebook name.
* Filter by functions: alphabetical A -> Z, Z -> A. 

# Future Features and Functionality

# Note Templates

| Column Name | Data Type |         Details           |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| type        | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* used in menu function to input pre-defined template into the body of the note