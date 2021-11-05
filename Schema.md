
##  Users Table
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Tracks Table
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| artist_id    | integer   | not null, indexed, foreign key |
| lyrics       | text      | not null                       |
| description  | text      |                                |
| album_id     | integer   | not null                       |
| producer_id  | integer   | not null                       |
| track_number | integer   |                                |
| views        | integer   |                                |
| genre        | string    | not null                       |
| title        | string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* index on artist_id
* artist_id references users
* index on producer_id
* producer_id references users

## Annotations Table
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| author_id         | integer   | not null, indexed, foreign key |
| track_id          | integer   | not null, indexed, foreign key |
| annotation_string | string    | not null                       |
| annotation_body   | string    | not null                       |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* index on author_id, references users
* index on track_id references tracks

## Comments Table
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| track_id    | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |

* index on track_id, refences tracks
* index on author_id, references users

## Upvotes Table
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| author_id     | integer   | not null, indexed, foreign key |
| annotation_id | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on author_id, references users
* index on annotation_id, references annotations