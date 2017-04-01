# API List
* [User API](#user-api)
* [Admin API](#admin-api)
* [Blog API](#blog-api)
*************
## User API
* [createUser](#createuser)
* [findUserByCredential](#finduserbycredential)
* [findUserByUsername](#finduserbyusername)
* [findUserById](#finduserbyid)
* [updateUser](#updateuser)
* [deleteUser](#deleteuser)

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

## Blog API
* [createBlog](#createblog)
* [findBlogById](#findblogbyid)
* [findBlogsByUserId](#findblogsbyuserid)
* [findTrendingBlogs](#findtrendingblogs)
* [updateBlog](#updateblog)
* [deleteBlog](#deleteblog)
* [addCommentForBlog](#addcommentforblog)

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

### findTrendingBlogs
* Method: GET
* URL: `/api/trend/blog?blogNum=blogNum`
Pass `blogNum` as the parameter of request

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
* URL: `/api/user/:userId/blog/:blogId/comment`
Pass a `comment object` as the request body, and `blogId`, `userId` in the URL
