# `users` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `username`  | string | not null, indexed  |
| `email`  | string | not null, indexed, unique |
| `password_digest`  | string | not null|
| `session_token` | string | not null, indexed, unique | 
| `location`	  | string | optional |
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`

# `recordings` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `audio_url`  | string | not null  |
| `image_url`  | string | not null  |
| `title`  | string | not null, indexed |
| `account_id`  | integer | not null, indexed |
| `description` | string | optional | 
| `tags`	| string | optional |
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |

* `account_id` references `users`
* index on `account_id`
