# Postgres Database Schema

## `users`

| **column name**     | **data type** | **details**              |  
|---------------------|---------------|--------------------------|
| `id`                | bigint        | not null, primary key    |   
| `username`          | string        | not null, indexed, unique|  
| `email`             | string        | not null, indexed, unique|
| `password_digest`   | string        | not null                 | 
| `session_token`     | string        | not null, indexed, unique|  
| `created_at`        | datetime      | not null                 |
| `updated_at`        | datetime      | not null                 |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many communities`
* `has_many friends`

## `communities`


| **column name**     | **data type** | **details**                    |  
|---------------------|---------------|--------------------------------|
| `id`                | bigint        | not null, primary key          |   
| `title`             | string        | not null                       |  
| `type`              | boolean       | not null                       |  
| `creator_id`        | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

* index on `creator`
* index on `member`
* `creator_id` references `users`
* `belongs_to author`
* `has_many members`
* `has_many channels`


## `channels`

| **column name**     | **data type** | **details**                    |  
|---------------------|---------------|--------------------------------|
| `id`                | bigint        | not null, primary key          |   
| `title`             | string        | not null                       |  
| `community_id`         | integer       | not null, indexed, foreign key |
| `author_id`         | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

* index on `author`
* index on `community`
* `community_id` references `community`
* `author_id` references `users`
* `belongs_to author`
* `belongs_to community`
* `has_many messages`

## `membership`

| **column name**     | **data type** | **details**                    |  
|---------------------|---------------|--------------------------------|
| `id`                | bigint        | not null, primary key          |  
| `community_id`         | integer       | not null, indexed, foreign key |
| `member_id`         | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

* index on `community`
* index on `member`
* `community_id` references `community`
* `member_id` references `users`
* `belongs_to member`
* `belongs_to community`

## `messages`

| **column name**     | **data type** | **details**                    |  
|---------------------|---------------|--------------------------------|
| `id`                | bigint        | not null, primary key          |  
| `body`              | string        | not null                       |
| `author_id`         | integer       | not null, indexed, foreign key |
| `channel_id`        | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

* index on `author`
* index on `channel`
* `author_id` references `users`
* `channel_id` references `users`
* `belongs_to author`
* `belongs_to channel`

