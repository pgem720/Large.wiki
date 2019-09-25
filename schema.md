## **Database Schema**

### **USERS**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | null                      |
| updated_at      | datetime  | null                      |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### **WRITE-UPS**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| body        | text      | not null, indexed, unique |
| author_id   | string    | not null, indexed, unique |
| created_at  | datetime  | null                      |
| updated_at  | datetime  | null                      |