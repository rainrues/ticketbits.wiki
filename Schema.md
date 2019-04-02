# Users
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| first_name | string | not null |
| last_name | string | not null |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| producer_name | string | indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| location_id | integer | |
| image_url | string | |

# Tickets
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| event_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |

# Events
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| start_date | integer | not null, indexed |
| end_date | integer | not null | 
| title | string | not null, indexed |
| start_time | integer | not null, indexed |
| end_time | integer | not null |
| age | integer | not null, indexed |
| low_price | integer | indexed |
| price | integer | not null, indexed |
| location | string | not null, indexed |
| about | text |  |
| num_tickets | integer |  |
| image_url | string |  |
| location_id | integer | |
| user_id | integer | not null, indexed, foreign key |
 + date, title, time, indexed and unique
 + user_id references event creator

# Likes
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| event_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |

# Following
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| follower_id | integer | not null, indexed, foreign key |
| followee_id | integer | not null, indexed, foreign key |
 + through association to followees events
 + follower_id and followee_id references users





### All tables will include timestamps and their id will be the primary key