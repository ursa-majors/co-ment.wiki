## AUTHENTICATION ROUTES

These are non-secured endpoints to handle user registration, login and validation. Refer to: [routes/authroutes.js](https://github.com/ursa-majors/co-ment/blob/master/routes/authroutes.js).

**Routes:**

1. [New user registration](#new-user-registration)
2. [New user validation](#new-user-validation)
3. [User login](#login)

**Summary:**

```
VERB      URL               DESCRIPTION
-------------------------------------------------------------------------
POST      /api/register     Save new user, email validation, return JWT
GET       /api/validate     Flip user model prop `validated` to true
POST      /api/login        Authenticate user, return JWT
```

#### NEW USER REGISTRATION

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### NEW USER VALIDATION

**Description:** 

**Expects:** 

**Example:**

**Returns:**

#### LOGIN

**Description:** 

**Expects:** 

**Example:**

**Returns:**
