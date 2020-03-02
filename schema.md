# Database Schema

## `users`

|column name   |data type   |details
|---|---|---|
| id  | integer  | not null, primary key  |
| username  | string  | not null, indexed, unique  |
| email  | string  | not null, indexed, unique  |  
| password_digest | string  | null: false  |
| session_token | string  | null: false, indexed, unique  |
| created_at | datetime  | null: false  |
| updated_at | datetime  | null: false  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
#

## `Friends`
| column name  | data type  | details |
|---|---|---|
| user_id  |  integer | null: false  |  
| friend_id  | integer  | null: false  |  
| created_at | datetime  | null: false  |
| updated_at | datetime  | null: false  |
* joins table connecting user and their friends
* index on `user_id` and `friend_id`
* user/friend combo will be unique
#

## `Payment`

| column name  | data type  | details |
|---|---|---|
| amount  | integer  | null:false  |
| description  | string  |   |
| payment_date  | date  | null: false  | 
| author_id  | integer | null: false  |
| recipient_id  | integer | null: false  |
| paid  | boolean  | default: false  | 
| created_at | datetime  | null: false  |
| updated_at | datetime  | null: false  |
* index on `author_id` and `recipient_id`

#

## `Likes`

| column name  | data type  | details |
|---|---|---|
| like_id  | integer  | null:false  | 
| user_id  | integer | null: false  |
| payment_id  | integer | null: false  |

#

## `Comments`

| column name  | data type  | details |
|---|---|---|
| comment_id  | integer  | null:false  | 
| comment | string | null: false  |
| user_id  | integer | null: false  |
| payment_id  | integer | null: false  |
| created_at | datetime  | null: false  |
| updated_at | datetime  | null: false  |
