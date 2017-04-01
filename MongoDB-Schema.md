# Model List
* [User Model](#user-model)
* [Admin Model](#admin-model)
* [Post Model](#post-model)
*********************
## User Model
User model save the user personal information.
* username: `String`
* password: `String`
* firstName: `String`
* lastName: `String`
* email: `String`
* phone: `String`
* gender: `String`
* age: `Number`
* weight: `Number`
* height: `Number`
* memberShip: `String`

## Admin Model

## Post Model
Post model save the post information, including the comments and likes.
* _poster: `String`, refer to `userId` of [user](#user-model)
* content: `String`
* postType: `"public"`, `"private"` or `"group"`
* likes: an `Array` of `String`, refer to `userId` of [user](#user-model)
* comments: an `Array` of `String`, refer to `commentId` of [comment](#comment-model)
* postDate: `Date`

## Blog Model
Blog model save the blog article information, including the comments and likes.
* _blogger: `String`, refer to `userId` of [user](#user-model)
* title: `String`
* content: `String`
* category: `String`
* likes: an `Array` of `String`, refer to `userId` of [user](#user-model)
* comments: an `Array` of `String`, refer to `commentId` of [comment](#comment-model)
* postDate: `Date`

## Comment Model
Comment model save the comment of the post.
* _user: `String`, refer to `userId` of [user](#user-model)
* _post: `String`, refer to `postId` of [post](#post-model)
* content: `String`
* commentDate: `Date`
