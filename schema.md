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
|season_id|integer||
|video_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## movies

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|video_id|integer||
|rating|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## tv_episodes

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|video_id|integer||
|season_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## tv_seasons

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|tv_show_id|integer||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## tv_shows

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|rating|string|not null|
|genre_id|integer|not null|
|description|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## genres

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## my_list

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|liker_id|integer|not null|
|movie_id|integer||
|tv_series_id|integer||
|created_at|datetime|not null|
|updated_at|datetime|not null|

