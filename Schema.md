# **users**

| column name     | data type    | details            |
| --------------  | ------------ | ------------------ |
| id              | integer      | not null, pk       |
| username        | string       | not null, unique   |
| password_digest | string       | not null           |
| session_token   | string       | not null, unique   |
| created_at      | datetime     | not null           |   
| updated_at      | datetime     | not null           |   

# **episodes**

| column name     | data type    | details            |
| --------------  | ------------ | ------------------ |
| id              | integer      | not null, pk       |
| asset_path      | string       | not null, unique   |
| title           | string       | not null, unique   |
| series_id       | integer      | not null, fk       |
| description     | varchar      | not null           |
| movie           | boolean      | not null           |

# **series**

| column name     | data type    | details            |
| --------------  | ------------ | ------------------ |
| id              | integer      | not null, pk       |
| name            | string       | not null, unique   |
| description     | varchar      | not null           |
| genre           | string       | not null           |
| movie           | boolean      | not null           |

# **comments**

| column name     | data type    | details            |
| --------------  | ------------ | ------------------ |
| id              | integer      | not null, pk       |
| user_id         | integer      | not null, fk       |
| body            | varchar      | not null           |
| parent_id       | integer      | internal fk        |  
| episode_id      | integer      | not null, fk       |
| created_at      | datetime     | not null           | 