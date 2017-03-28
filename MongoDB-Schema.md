# Model List
* [User Model](#user-model)
* [Admin Model](#admin-model)
* [Post Model](#post-model)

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
* _poster: `String`, the `userId` of the creator of the post
* content: `String`
* postType: `"public"`, `"private"` or `"group"`
* like: an array of `userId`
* comment: an array of `userId`, corresponding to the comments and date.
* postDate: the date of post created.