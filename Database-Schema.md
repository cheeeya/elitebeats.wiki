# Schema
## `users`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|info|text|
|follows_id|integer|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `follows_id` references `users`

## `songs`

| column name | data type | details |
|-|-|-|
|id|integer|not null| primary key|
|author_id|integer|not null, indexed, foreign key|
|title|string|not null|
|plays|integer|default: 0|
|reposts|integer|default: 0|
|description|text|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `author_id` references `users`
## `comments`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|song_id|integer|not null, indexed, foreign key|
|author_id|integer|not null, indexed, foreign key|
|body|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `author_id` references `users`
* `song_id` references `songs`


## `likes` - bonus
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|song_id|integer|not null, indexed, foreign key|
|id|integer|not null, primary key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `user_id` references `users`
* `song_id` references `songs`
* index on `[:song_id, :user_id], unique: true`