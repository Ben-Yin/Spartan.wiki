# API List
* [User API](#user-api)
* [Blog API](#blog-api)
* [Post API](#post-api)
* [Comment API](#comment-api)
* [Training API](#training-api)
*************
## User API
* [createUser](#createuser)
* [findUserByCredential](#finduserbycredential)
* [findUserByUsername](#finduserbyusername)
* [findUserById](#finduserbyid)
* [updateUser](#updateuser)
* [deleteUser](#deleteuser)
* [login](#login)
* [logout](#logout)
* [register](#register)
* [findUserFollowing](#finduserfollowing)
* [findUserFollower](#finduserfollower)


### createUser
* Method: POST
* URL: `/api/user`
Pass a `user object` as the request body.

### findUserByCredential
* Method: GET
* URL: `/api/user?username=username&password=password`
Pass `username` and `password` as the parameters of request

### findUserByUsername
* Method: GET
* URL: `/api/user?username=username`
Pass `username` as the parameter of request

### findUserById
* Method: GET
* URL: `/api/user/userId`
Pass `userId` in the URL

### updateUser
* Method: PUT
* URL: `/api/user/userId`
Pass a `user object` as the request body, and `userId` in the URL.

### deleteUser
* Method: DELETE
* URL: `/api/user/userId`
Pass `userId` in the URL

### login
* Method: GET
* URL: `/api/login`

### logout
* Method: GET
* URL: `/api/logout`

### register
* Method: GET
* URL: `/api/register`

### findUserFollowing
* Method: GET
* URL: `/api/user/:userId/following`

### findUserFollower
* Method: GET
* URL: `/api/user/:userId/follower`

## Blog API
* [createBlog](#createblog)
* [findBlogById](#findblogbyid)
* [findBlogsByUserId](#findblogsbyuserid)
* [findBlogByConditions](#findblogbyconditions)
* [updateBlog](#updateblog)
* [deleteBlog](#deleteblog)
* [addCommentForBlog](#addcommentforblog)
* [findAllBlogs](#findallblogs)
* [findBlogsByBlogger](#findblogsbyblogger)

### createBlog
* Method: POST
* URL: `/api/user/:userId/blog`
Pass a `blog object` as the request bod, and `userId` in the URL

### findBlogById
* Method: GET
* URL: `/api/blog/:blogId`
Pass `blogId` in the URL

### findBlogsByUserId
* Method: GET
* URL: `/api/user/:userId/blog`
Pass `userId` in the URL

### findBlogByConditions
* Method: GET
* URL: `/api/blog`

### findBlogsByCategory
* Method: GET
* URL: `/api/blog?category=category`
Pass `category` in the URL

### updateBlog
* Method: PUT
* URL: `/api/blog/:blogId`
Pass a `blog object` as the request body, and `blogId` in the URL

### deleteBlog
* Method: DELETE
* URL: `/api/blog/:blogId`
Pass `blogId` in the URL

### addCommentForBlog
* Method: POST
* URL: `/api/blog/:blogId/comment`
Pass a `comment object` as the request body, and `blogId` in the URL

### findAllBlogs
* Method: GET
* URL: `/api/find/blogs`

### findBlogsByBlogger
* Method: GET
* URL: `/api/find/blogs/by/:blogger`

## Post API
* [createPost](#createpost)
* [findPostById](#findpostbyid)
* [findPostsByUserId](#findpostsbyuserid)
* [findPostByConditions](#findpostbyconditions)
* [updatePost](#updatepost)
* [deletePost](#deletepost)
* [addCommentForPost](#addcommentforpost)
* [findAllPosts](#findallposts)
* [findPostByPoster](#findpostbyposter)

### createPost
* Method: POST
* URL: `/api/user/:userId/post`

### findPostById
* Method: GET
* URL: `/api/post/:postId`

### findPostsByUserId
* Method: GET
* URL: `/api/user/:userId/post`

### findFollowingPostByUserId
* Method: GET
* URL: `/api/post/following/:userId`

### findPostByConditions
* Method: GET
* URL: `/api/post`

### updatePost
* Method: PUT
* URL: `/api/post/:postId`

### deletePost
* Method: DELETE
* URL: `/api/post/:postId`

### addCommentForPost
* Method: POST
* URL: `/api/post/:postId/comment`

### findAllPosts
* Method: GET
* URL: `/api/find/posts`

### findPostByPoster
* Method: GET
* URL: `/api/find/posts/by/:poster`