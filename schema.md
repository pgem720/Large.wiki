## **Database Schema**

### **USERS**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### **STORIES**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | text      | not null, indexed, unique |
| body        | text      | not null, indexed, unique |
| comment     | text      | not null, indexed, unique |
| category    | string    | not null, indexed, unique |
| author_id   | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

### **LIKES**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed, unique |
| writeup_id  | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on [:writeup_id, :user_id], unique: true

### **COMMENTS**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed, unique |
| writeup_id  | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


