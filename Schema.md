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
| title | string  | not null， indexed|
| subtitle | text  | not null|
| category_id | integer  | not null, indexed, foreign key|
| location_id | integer  | not null, indexed, foreign key|
| picture_url | string  | not null|
| video_url | string  | optional |
| funding_goal | integer  | not null|
| launch_date | date  | optional |
| duration | date  | not null|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on title, unique: ture
* index on creator_id, unique: ture
* index on category_id, unique: ture
* index on location_id, unique: ture
* creator_id references users
* category_id references categories
* location_id references locations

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
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on project_id, unique: true
* project_id references projects

## Backs
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| backer_id | integer  | not null, indexed, foreign key|
| reward_id | integer  | not null, indexed, foreign key|
| pledge_back_amount | integer  | not null|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on backer_id, unique: true
* index on reward_id, unique: true
* backer_id reference users
* reward_id reference rewards

## Categories
| column name  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| category_name | string  | not null, indexed unique|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on category_name, unique: ture

## Locations
| column name  | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| location | string  | not null, indexed unique|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on location, unique: ture


## Likes (Bonus skip for now)
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| liker_id | integer  | not null, indexed, foreign key|
| project_id | integer  | not null, indexed, foreign key|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on liker_id, unique: true
* index on project_id, unique: true
* liker_id reference users
* project_id reference projects


## Payments (Bonus skip for now)
| column name | data type |details |
| ------ | --------- | --------- | 
| id | integer  | not null, primary key|
| backer_id | integer  | not null, indexed, foreign key|
| reward_id | integer  | not null, indexed, foreign key|
| payment | integer  | not null|
| card_number | integer  | not null, indexed unique|
| card_holder | string  | not null, indexed unique|
| exp | date  | not null|
| cvc | integer  | not null|
| zip | integer  | not null|
| save_cc_info | boolean  | not null|
| created_at | datetime  | not null|
| updated_at | datetime  | not null|
* index on backer_id, unique: true
* index on reward_id, unique: true
* backer_id reference users
* reward_id reference rewards



