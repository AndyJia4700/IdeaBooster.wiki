# Postgres Database Schema
## users
| column  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| username | string  | not null, indexed unique|
| email | string  | not null, indexed unique|
| password_digest | string  | not null|
| session_token | string  | not null, indexed, unique|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|

## Projects
| column  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| creator_id | integer  | not null, foreign key|
| title | string  | not null|
| subtitle | text  | not null|
| category_id | integer  | not null|
| location | string  | not null|
| picture_url | string  | not null|
| video_url | string  | optional |
| funding_goal | integer  | not null|
| launch_date | date  | optional |
| duration | integer/date  | not null, primary key|






