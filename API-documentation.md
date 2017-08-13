## API route Summary

```
========================== Route Descriptions ==============================
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
GET       /api/profiles             Get all profiles
GET       /api/profile/:id          Get a user's profile
PUT       /api/profile/:id          Update user's own profile
DELETE    /api/profile/:id          Delete user's own profile

GET       /api/posts                Get all posts
GET       /api/posts?role=          Get all mentor OR mentee posts
GET       /api/posts?id=            Get single post

POST      /api/posts                Create new post
PUT       /api/posts/:id            Update single post
DELETE    /api/posts/:id            Delete single post

POST      /api/contact/:user_id     Contact a mentor/mentee
```

