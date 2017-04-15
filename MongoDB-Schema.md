# Model List
* [User Model](#user-model)
* [Blog Model](#blog-model)
* [Post Model](#post-model)
* [Comment Model](#comment-model)
* [Training Model](#training-model)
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
* avatar: `String`
* usertype: `{type: String, enum: ["MemberShip", "Coach", "Admin"]}`
* selfIntro: `String`

## Blog Model
Blog model save the blog article information, including the comments and likes.
* _blogger: `String`, refer to `userId` of [user](#user-model)
* bloggerName: `String`
* title: `String`
* content: `String`
* category: `String`
* likes: an `Array` of `String`, refer to `userId` of [user](#user-model)
* comments: an `Array` of `String`, refer to `commentId` of [comment](#comment-model)
* postDate: `Date`

## Post Model
Post model save the post information, including the comments and likes.
* _poster: `String`, refer to `userId` of [user](#user-model)
* posterName: `String`
* content: `String`
* imageUrl: `String`
* likes: an `Array` of `String`, refer to `userId` of [user](#user-model)
* comments: an `Array` of `String`, refer to `commentId` of [comment](#comment-model)
* postDate: `Date`

## Comment Model
Comment model save the comment of the post.
* _user: `String`, refer to `userId` of [user](#user-model)
* commenterName: `String`
* _post: `String`, refer to `postId` of [post](#post-model)/[blog](#blog-model)/[training](#training-model)
* content: `String`
* commentDate: `Date`

## Training Model
Training model save the training courses.
* _coach: `String`, refer to `userId` of [user](#user-model)
* category: `String`
* description: `String`
* title: `String`
* videoUrl: `String`
* source: `String`
* coachName: `String`
* likes: an `Array` of `String`, refer to `userId` of [user](#user-model)
* comments: an `Array` of `String`, refer to `commentId` of [comment](#comment-model)
* createDate: `Date`