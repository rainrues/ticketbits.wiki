# Users
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |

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
| date | integer | not null, indexed |
| title | string | not null, indexed |
| time | integer | not null, indexed |
| age | integer | not null, indexed |
| price | integer | not null, indexed |
| location | string | not null, indexed |
| about | text |  |
| image_url | string |  |
| author_id | integer | not null, indexed, foreign key |
 + date, title, time, indexed and unique
 + author_id references users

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

# Tags
|column name | data type |  details |
|:----------:|:---------:|:------:|
| id | integer | not null |
| tag | string | not null, indexed, unique |
| event_id | integer | not null, indexed, foreign key |





### All tables will include timestamps and their id will be the primary key