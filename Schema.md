# Postgres Database Schema for Ooify

***
## **Users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key, not null     |
| name            | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on name
* index on email, unique: true
* index on session_token, unique: true


## **Artists**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null, indexed     |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on name

## **Albums**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| name         | string    | not null, indexed     |
| artist_id    | integer   | not null, indexed     |
| release_year | datetime  | not null              |
| label        | string    | not null              |
| runtime      | integer   | not null              |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on name
* index on artist_id

## **Tracks**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| name         | string    | not null, indexed     |
| artist_id    | integer   | not null, indexed     |
| album_id     | integer   | not null, indexed     |
| runtime      | integer   | not null              |
| track_number | integer   | not null              |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on name
* index on artist_id
* index on album_id

## **Playlists**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null, indexed     |
| user_id     | integer   | not null, indexed     |
| runtime     | integer   | not null              |
| public      | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
