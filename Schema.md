### **users**

| column name     | data type    | details            |
| --------------  | ------------ | ------------------ |
| id              | integer      | not null, pk       |
| username        | string       | not null, unique   |
| password_digest | string       | not null,          |
| session_token   | string       | not null, unique   |
| created_at      | datetime     | not null           |   
| updated_at      | datetime     | not null           |   