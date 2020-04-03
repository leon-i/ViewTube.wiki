## Frontend Routes  
  
**Organization of components:**
* `Root`
  * `App`
    * `Navbar`
    * **Main Content**  
    * `Footer`
  
The following routes will render components as the **Main Content**
  
* `/`  
  * `Splash`
* `/login`
  * `NewSessionForm`
* `/signup`  
  * `NewUserForm`  
* `/users/:userId`  
  * `ChannelComponent`
  * `VideoIndex`  
    * `VideoIndexItem`
* `/videos/:videoId`  
  * `VideoShow`  
  * `CommentIndex`
    * `CommentIndexItem`  
* `/videos/new`  
  * `VideoForm`  
* `/comments/new`  
  * `CommentForm`
* `/results`
  * `SearchIndex`
    * `SearchIndexItem`