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

## movies

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|description|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## actors

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## movie_castings

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|director_id|integer|not null|
|actor_id|integer|not null|
|movie_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## tv_show_castings

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|director_id|integer|not null|
|actor_id|integer|not null|
|tv_show_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## liked_movies

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|liker_id|integer|not null|
|movie_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## liked_tv_shows

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|director_id|integer|not null|
|actor_id|integer|not null|
|tv_show_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

