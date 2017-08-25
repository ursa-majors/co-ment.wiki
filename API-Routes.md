## API ROUTES

These are secured endpoints to handle database queries. Refer to: [routes/apiroutes.js](https://github.com/ursa-majors/co-ment/blob/master/routes/apiroutes.js).

**There are four basic API route categories:**

1. [**Profile** routes](#user-profile-routes) - for retrieving, modifying and deleting user profiles.

    * [Get all user profiles](#getting-all-user-profiles)
    * [Get a single user's profile](#getting-a-single-user-profile)
    * [Update a user's profile](#updating-a-user-profile)
    * [Delete a user's profile](#deleting-a-user-profile)

2. [**Post** routes](#post-routes) - for CRUD operations related to mentor/mentee 'wanted ads'.

    * [Get posts](#getting-posts)
    * [Create a new post](#creating-posts)
    * [Update a post](#updating-posts)
    * [Delete a post](#deleting-posts)

3. [**Contact** routes](#contact-routes) - used to dispatch emails to other users.

    * [Contact another mentor/mentee](#contacting-another-user)

4. [**Connection** routes](#connection-routes) - for creating and managing mentor-mentee connections.

    * [Create a mentor/mentee connection](#creating-connections)
    * [Get all list of the user's own connections](#getting-connections)
    * [Update a connection's status & date](#updating-connections)

### USER PROFILE ROUTES

```
========================== Route Descriptions ==============================
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
GET       /api/profiles             Get all profiles
GET       /api/profile/:id          Get a user's profile
PUT       /api/profile/:id          Update user's own profile
DELETE    /api/profile/:id          Delete user's own profile
```

#### GETTING ALL USER PROFILES

**Description:** Secured route that returns all user profiles found in the database.

**Expects:** the http GET request must include

1.   an Authorization header with the user's JWT

**Example:**

_Using Axios_

```javascript
// Set Auth header w/JWT. Sent with all ajax requests
axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;

// ajax!
axios.get('/api/profiles')
    .then( (profiles) => {
        // deal with the data
        console.log(`profiles; ${profiles}`);
    })
    .catch(err => {
        // deal with the error
        console.log(`Error: ${err}`);
    });

```

**Returns:** JSON; an array of user profile objects. Example response:

```JSON
[
    {
        "_id": "90b27f185a380a1598ffc510",
        "updatedAt": "2017-08-08T20:58:29.143Z",
        "createdAt": "2017-08-08T20:32:58.031Z",
        "email": "user003@hahaha.com",
        "username": "user003",
        "languages": [
            "English"
        ],
        "ghUserName": "user003",
        "ghProfile": {},
        "time_zone": "UTC -6",
        "skills": [],
        "certs": [],
        "validated": true
    },
    {
        "_id": "8b5006fd97bd80d3b57deb3e",
        "updatedAt": "2017-08-09T22:25:23.789Z",
        "createdAt": "2017-08-09T20:30:11.332Z",
        "email": "user006@hahaha.com",
        "username": "user006",
        "languages": [
            "English",
            "Spanish",
            "Hebrew"
        ],
        "ghUserName": "user006",
        "ghProfile": {},
        "time_zone": "UTC -8",
        "skills": [],
        "certs": [],
        "validated": true
    },
    {
        "_id": "3840059aa48cf0795466926f",
        "updatedAt": "2017-08-11T20:46:06.129Z",
        "createdAt": "2017-08-10T23:47:55.047Z",
        "email": "user007@hahaha.com",
        "username": "user007",
        "languages": [
            "English",
            "Spanish"
        ],
        "ghUserName": "user007",
        "ghProfile": {},
        "time_zone": "UTC -8",
        "skills": [
            "JavaScript",
            "SASS"
        ],
        "certs": [],
        "validated": true
    }
]
```

#### GETTING A SINGLE USER PROFILE

```
========================== Route Description ===============================
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
GET       /api/profile/:id          Get a user's profile
```

**Description:** Secured route that returns a single user profile from the database.

**Expects:** the http GET request must include

1.  an Authorization header with the user's JWT.
2.  the target user's **id** as a request parameter. For example:
    `/api/profile/12345abc6789defg0123hijk`

**Returns:** JSON user object. Example response:

```JSON
{
    "_id": "90b27f185a380a1598ffc510",
    "updatedAt": "2017-08-08T20:58:29.143Z",
    "createdAt": "2017-08-08T20:32:58.031Z",
    "email": "user003@hahaha.com",
    "username": "user003",
    "languages": [
        "English"
    ],
    "ghUserName": "user003",
    "ghProfile": {},
    "time_zone": "UTC -6",
    "skills": [],
    "certs": [],
    "validated": true
}
```

#### UPDATING A USER PROFILE

```
========================== Route Description ===============================
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
PUT       /api/profile/:id          Update user's own profile
```

**Description:** Secured route that updates a user's profile in the database.

**Expects:** the http PUT request must include

1.  an Authorization header with the user's JWT.
2.  the target user's **id** as a request parameter. For example:
    `/api/profile/12345abc6789defg0123hijk`
3.  profile updates as request **body** properties. Example PUT request using Axios:

    ```javascript
    const body = {
        pref_lang: 'English',
        certs: ['CCNA', 'Oracle'],
        time_zone: 'UTC-8',
        ghUserName: 'user008'
    };
    
    axios.put(`/api/posts/${target_user_id}`, body)
        .then( /* ... */ );
    ```

**Returns:** Success message and updated JSON user profile object on success:


```JSON
{
    "message": "User updated!",
    "user": {
        "_id": "12345abc6789defg0123hijk",
        "username": "user008",
        "__v": 0,
        "ghUserName": "user008",
        "ghProfile": {},
        "time_zone": "UTC+0",
        "updatedAt": "2017-08-13T12:17:48.951Z",
        "skills": [],
        "certs": [
            "CCNA",
            "Oracle"
        ],
        "pref_lang": [
            "English"
        ],
        "validated": false
    }
}
```

#### DELETING A USER PROFILE

```
========================== Route Description ===============================
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
DELETE    /api/profile/:id          Delete user's own profile
```

**Description:** Secured route to delete a user's profile from the database. This also "deletes" all the user's posts (by setting the posts `deleted` flag to `true`).

>This is a destructive delete operation - the database record is actually deleted. In contrast with the _delete post_ route, which just sets a `deleted` flag in the database record but does not physically delete it, this route will physically delete a user's record. This decision was made out of respect for user privacy - if you want to delete your profile, you have that right.

**Expects:** the http DELETE request must include

1.  an Authorization header with the user's JWT.
2.  the user's **id** as a request parameter. For example:
    `/api/profile/12345abc6789defg0123hijk`

**Returns:** Success message and the deleted user profile object on success.

### POST ROUTES

```
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
GET       /api/posts                Get all posts
GET       /api/posts?role=          Get all mentor OR mentee posts
GET       /api/posts?id=            Get single post
POST      /api/posts                Create new post
PUT       /api/posts/:id            Update single post
DELETE    /api/posts/:id            Delete single post
```

#### GETTING POSTS

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### CREATING POSTS

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### UPDATING POSTS

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### DELETING POSTS

**Description:** 

**Expects:** 

**Example:**

**Returns:**


### CONTACT ROUTES

```
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
POST      /api/contact/:user_id     Contact a mentor/mentee
```

#### CONTACTING ANOTHER USER

**Description:** 

**Expects:** 

**Example:**

**Returns:**

### CONNECTION ROUTES

```
========================== Route Descriptions ==============================
VERB      URL                       DESCRIPTION
----------------------------------------------------------------------------
POST      /api/connect              Create a mentor/mentee connection
GET       /api/connections          Get all user's own connections
POST      /api/updateconnection     Update a connection's status & date
```

#### CREATING CONNECTIONS

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### GETTING CONNECTIONS

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### UPDATING CONNECTIONS

**Description:** 

**Expects:** 

**Example:**

**Returns:**