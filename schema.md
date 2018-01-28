# users

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| email           | string        | not null, unique, indexed |
| name            | string        | null                      |
| gender          | string        | null                      |
| birth_year      | integer       | null                      |
| postal_code     | integer       | null                      |
| password_digest | string        | not null                  |
| session_token   | string        | not null, unique          |
| image_url       | string        | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

# stations

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| station_name    | string        | not null                  |
| description     | text          | null                      |
| image_url       | string        | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
| user_id         | integer       | not null, foreign key     |

# bands

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| band_name       | string        | not null, unique, indexed |
| image_url       | string        | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

# albums

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| album_name      | string        | not null, unique, indexed |
| release_year    | integer       | not null                  |
| image_url       | string        | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
| band_id         | integer       | not null, foreign key     |

# tracks

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| title           | string        | not null, unique, indexed |
| lyrics          | text          | null                      |
| ord             | integer       | not null                  |
| image_url       | string        | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
| album_id        | integer       | not null, foreign key     |

# likes

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, foreign key     |
| track_id        | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |


# dislikes

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, foreign key     |
| track_id        | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |


# tags

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| station_id      | integer       | not null, foreign key     |
| track_id        | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |