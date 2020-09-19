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
| birthdate       | datetime  | not null                  |
| gender          | datetime  | not null                  |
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
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
| image_url   | string    | unique, not null      |
| bio         | text      | not null              |
* index on name

## **Albums**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| name         | string    | not null, indexed     |
| artist_id    | integer   | not null, indexed     |
| release_year | datetime  | not null              |
| label        | string    | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
| album_image_url | string | not null, unique      | 

* index on name
* index on artist_id

## **Tracks**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| name         | string    | not null, indexed     |
| album_id     | integer   | not null, indexed     |
| artist_id    | integer   | not null, indexed     |
| runtime      | integer   | not null              |
| track_number | integer   | not null              |
| url          | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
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

## **Followed Playlists**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| playlist_id | integer   | not null              |
| follower_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## **Playlist Tracks**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| playlist_id | integer   | not null              |
| track_id    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## **Liked Songs**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | not null              |
| track_id    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## **Followed Artists**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | not null              |
| artist_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## **Saved Albums**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | not null              |
| album_id    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |