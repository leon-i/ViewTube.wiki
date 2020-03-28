## Database Schema  
  
### **users**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `email`       | string        | not null, indexed, unique |
| `username`    | string        | not null, indexed, unique |
| `first_name`  | string        | not null, indexed |
| `last_name`   | string        | not null, indexed |
| `password_digest` | string    | not null |
| `session_token` | string      | not null, indexed, unique |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |

### **videos**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `uploader_id` | integer       | not null, indexed, foreign_key |
| `title`       | string        | not null, indexed |
| `description` | text          | optional |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |

### **comments**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `author_id`   | integer       | not null, indexed, foreign_key |
| `video_id`    | integer       | not null, indexed, foreign_key |
| `parent_comment_id` | integer       | indexed, foreign_key |
| `body`        | text          | not null |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |

### **likes**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `liker_id`    | integer       | not null, indexed, foreign_key |
| `likeable_id` | integer       | not null, indexed, foreign_key, polymorphic |
| `likeable_type` | string      | not null, indexed |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |