# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Posts
* Logged in users can view posts on the sites main page
    * `GET /api/posts`
* A logged in user may create a post and see it populate directly on the page without causing a refresh/redirect.
  * `POST /api/posts/new_post`
* A logged in user may edit their post caption and see it change directly on the post without causing a refresh/redirect.
  * `PUT /api/posts/:id`
* A logged in user may delete their post and see it be removed directly on the main page without causing a refresh/redirect.
  * `DELETE /api/posts/:id`

## Comments 
* Anyone can view comments on its respective post
    * `GET /api/:post_id/comments`
* A logged in user may create a comment and see it populate directly on the post without causing a refresh/redirect.
  * `POST /api/:post_id/comments/new_comment`
* A logged in user may delete their comments and see it be removed directly on the page without causing a refresh/redirect.
  * `DELETE /api/:post_id/comments/:comment_id`
* A logged in user may edit their comment and see it changed directly on the page without refresh.
  * `PUT /api/:post_id/comments/:commentId`

## Follows 
* A user can follow another user to see their posts
    * `POST /api/follow/:user_id`
* A user can unfollow another user
  * `DELETE /api/unfollow/:user_id`

## Likes
* A user can like a post
    * `POST /api/likes/:post_id`
* A user can unlike a post 
   * `DELETE /api/likes/:post_id`

