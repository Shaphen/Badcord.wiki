`users`
| column name       | data type     | details                   |
| ----------------- |:-------------:| --------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password digest` | string        | not null                  |
| `session token`   | string        | not null, indexed, unique |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
__________________________________________________________________

`servers`
| column name       | data type     | details                   |
| ----------------- |:-------------:| --------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password digest` | string        | not null                  |
| `session token`   | string        | not null, indexed, unique |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |
__________________________________________________________________

`channels`
| column name       | data type     | details                   |
| ----------------- |:-------------:| --------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password digest` | string        | not null                  |
| `session token`   | string        | not null, indexed, unique |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |
__________________________________________________________________

`messages`
| column name       | data type     | details                   |
| ----------------- |:-------------:| --------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password digest` | string        | not null                  |
| `session token`   | string        | not null, indexed, unique |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |
__________________________________________________________________