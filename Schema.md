# Postgres Database Schema
## users
| column name  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| username | string  | not null, indexed unique|
| email | string  | not null, indexed unique|
| password_digest | string  | not null|
| session_token | string  | not null, indexed, unique|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on username, unique: ture
* index on email, unique: ture
* index on session_token, unique: ture

## Projects
| column name  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| creator_id | integer  | not null, indexed, foreign key|
| title | string  | not null|
| subtitle | text  | not null|
| category_id | integer  | not null, indexed, foreign key|
| location | string  | not null|
| picture_url | string  | not null|
| video_url | string  | optional |
| funding_goal | integer  | not null|
| launch_date | date  | optional |
| duration | date  | not null|
* index on title, unique: ture
* index on category_id, unique: ture

## Rewards
| column name  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| project_id | integer  | not null, indexed, foreign key|
| title | string  | not null|
| pledge_amount | integer  | not null|
| description | text  | not null|
| estimated_delivery | date  | not null|
| shipping_option | string  | not null|
| reward_quantity | integer  | not null|
| time_limit | date  | not null|

## Backings
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| backer_id | integer  | not null, indexed, foreign key|
| back_project_id | integer  | not null, indexed, foreign key|
| pledge_back_amount | integer  | not null|

## Searchs
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| name_search | text  | not null|
| category_search_id | integer  | optional, indexed, foreign key|
| location_search_id | integer  | optional, indexed, foreign key|
| launch_date_search_id | integer  | optional, indexed, foreign key|
| project_search_id | integer  | optional, indexed, foreign key|


## Likes
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| user_id | integer  | not null, indexed, foreign key|
| project_id | integer  | not null, indexed, foreign key|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|


## Credit card payments
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| backing_id | integer  | not null, indexed, foreign key|
| payment | integer  | not null|
| card_number | integer  | not null, indexed unique|
| card_holder | string  | not null, indexed unique|
| exp | date  | not null|
| cvc | integer  | not null|
| zip | integer  | not null|
| save_cc_info | boolean  | not null|


