# User-facing routes

## `/login`
This page displays a log in form
  * `GET /login`
  * `POST /login`
<br />

## `/signup`
This page displays a signup form.
  * `GET /signup`
  * `POST /signup`
<br />

## `/` the landing page
This is the landing page, which displays posts from each follower. Every page will have a navigation bar with login/signup or logout buttons. On this page you will be able to edit/delete your posts and create new ones.
   * `GET /`
   * `POST api/posts/new_post`
   * `PUT api/posts/:id`
   * `DELETE api/posts/:id`
<br />


## `/:userId`
This is the individual user page where they can see all of their own posts.
    * `GET api/:userId/posts`



