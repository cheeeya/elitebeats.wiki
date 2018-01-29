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
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `songs`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|title|string|not null|
|plays|integer|default: 0|
|likes|integer|default: 0|
|reposts|integer|default: 0|
|description|text|

## `comments`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|