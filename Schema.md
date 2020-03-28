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

Indicies
* `email, unique: true`
* `username, unique: true`
* `first_name`
* `last_name`
* `session_token, unique: true`

***

### **videos**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `uploader_id` | integer       | not null, indexed, foreign_key |
| `title`       | string        | not null, indexed |
| `description` | text          | optional |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |

Indices
* `uploader` references `users`
* `title`

***

### **comments**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `author_id`   | integer       | not null, indexed, foreign_key |
| `commentable_id` | integer    | not null, indexed, foreign_key, polymorphic |
| `commentable_type` | string   | not null, indexed |
| `body`        | text          | not null |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |

Indicies
* `author_id` references `users`
* `[commentable_id, commentable_type]` references `videos` or `comments`

***

### **likes**

|  Column Name  |   Data Type   |    Details   |
|:------------- |:-------------:| ------------ |
| `id`          | integer       | not null, primary key |
| `liker_id`    | integer       | not null, indexed, foreign_key |
| `likeable_id` | integer       | not null, indexed, foreign_key, polymorphic |
| `likeable_type` | string      | not null, indexed |
| `dislike`     | boolean       | default: false |
| `created_at`  | datetime      | not null |
| `updated_at`  | datetime      | not null |

Indicies
* `liker_id` references `users`
* `[likeable_id, likeable_tpe]` references `videos` or `comments`

Notes  
 * `dislike` defaults to `false` indicating that the data entry is counted as a **like**, whereas when entered as `true`, the data entry is counted as a **dislike**