`users`
| column name       | data type     | details                   |
| ----------------- |:-------------:| --------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `img_url`         | string        | allow null                |
| `password digest` | string        | not null                  |
| `session token`   | string        | not null, indexed, unique |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
__________________________________________________________________

`servers`
| column name       | data type     | details                         |
| ----------------- |:-------------:| --------------------------------|
| `id`              | integer       | not null, primary key           |
| `name`            | string        | not null, indexed               |
| `owner_id`        | integer       | not null, indexed,  foreign key |
| `created at`      | datetime      | not null                        |
| `updated at`      | datetime      | not null                        |

* `owner_id` references `users`
* index on `owner_id`
__________________________________________________________________

`server_members`
| column name       | data type     | details                         |
| ----------------- |:-------------:| --------------------------------|
| `id`              | integer       | not null, primary key           |
| `member_id`       | string        | not null, indexed               |
| `server_id`       | integer       | not null, indexed,  foreign key |
| `created at`      | datetime      | not null                        |
| `updated at`      | datetime      | not null                        |

* `member_id` references `users`
* `server_id` references `servers`
* index on `member_id` and `server_id`
__________________________________________________________________

`channels`
| column name       | data type     | details                        |
| ----------------- |:-------------:| -------------------------------|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null,                      |
| `server_id`       | integer       | not null, indexed, foreign key |
| `created at`      | datetime      | not null                       |
| `updated at`      | datetime      | not null                       |

* `owner_id` references `servers`
* index on `server_id`
__________________________________________________________________

`channel_messages`
| column name       | data type     | details                        |
| ----------------- |:-------------:| -------------------------------|
| `id`              | integer       | not null, primary key          |
| `body`            | text          | not null                       |
| `author_id`       | integer       | not null, indexed, foreign key |
| `channel_id`      | integer       | not null, indexed, foreign key |
| `created at`      | datetime      | not null                       |
| `updated at`      | datetime      | not null                       |

* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`
__________________________________________________________________

`private_messages`
| column name       | data type     | details                        |
| ----------------- |:-------------:| -------------------------------|
| `id`              | integer       | not null, primary key          |
| `body`            | text          | not null                       |
| `sender_id`       | integer       | not null, indexed, foreign key |
| `receiver_id`     | integer       | not null, indexed, foreign key |
| `created at`      | datetime      | not null                       |
| `updated at`      | datetime      | not null                       |

* `sender_id` references `users`
* `receiver_id` references `users`
* index on `sender_id`
* index on `receiver_id`