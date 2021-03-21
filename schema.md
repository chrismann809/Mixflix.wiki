# Postgres Database Schema

## users

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## videos

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|description|string|not null|
|genre_id|integer|not null|
|video_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## genres

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## liked_videos

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|liker_id|integer|not null|
|video_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

