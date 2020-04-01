## HTML  
* **`GET`** request to **`StaticPagesController#root`**  

## API Endpoints
### `users`
* **`GET /api/users`**
  * Returns user information and uploaded videos
* **`POST /api/users`**
  * New user creation (sign-up)

### `session`
* **`POST /api/session`**
  * User login
* **`DELETE/api/users`**
  * User logout

### `videos`
* **`GET /api/videos`**
  * Returns relevant videos, filtered by `data` and `params`
* **`GET /api/videos/:videoId`**
  * Returns single video corresponding to `videoId`
* **`POST /api/videos`**
  * Creates a new video
* **`PATCH /api/videos/:videoId`**
  * Edits an existing video
* **`DELETE /api/videos/:videoId`**
  * Deletes an existing video  
  
### `comments`
* **`GET /api/videos/:videoID/comments`**
  * Returns comments posted on the video identified by `videoId`
* **`GET/api/videos/:videoId/comments/:commentId/comments`**
  * Returns replies made to comment identified by `commentId`
* **`POST /api/videos/:videoID/comments`**
  * Creates new comment on a video
* **`POST /api/videos/:videoId/comments/:commentId/comments`**
  * Creates reply to comment
* **`PATCH /api/videos/:videoId/comments/:commentId`**
  * Edits an existing comment 
* **`DELETE/api/videos/:videoId/comments/:commentId`**
  * Deletes an existing comment

### `likes`
* **`POST /api/videos/:videoID/likes`**
  * Like/dislike a video
* **`DELETE /api/videos/:videoId/likes`**
  * Remove a like/dislike you made on a video
* **`POST /api/videos/:videoID/comments/:commentID/likes`**
  * Like/dislike a comment
* **`DELETE /api/videos/:videoId/comments/:commentId/likes`**
  * Remove a like/dislike you made on a comment