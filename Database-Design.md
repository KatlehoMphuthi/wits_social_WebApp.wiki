# Sprint 1

### Procedures:

For the first sprint, our client requested that we create a register and login system for their platform which will then lead to a landing page. We have chosen the user profile as a landing page so we will have to collect additional information for that page. We will create a database that stores and secures user credentials alongside the additional information, then use those details for the authentication process when logging in users.

### Business Rules:

1. A user can register one and only one account, an account can only be registered under one and only one user.
2. A user can recover one and only one password, a password can only be recovered by its user.

### Initial Developement
![Figure 1](https://drive.google.com/uc?export=view&id=1r5pFOOS7FNZWEl2fpPE5zOAGdjfnElD3)

_**Figure 1**: Initial ERD diagram_


### Initial development issues:

1.  Where is the answer to the recovery question stored?
2.  The attributes(degree and faculty ) in the USER entity are redundant and may give rise to storage issues.
3.  Password attribute is redundant and might cause a data anomaly.

### Resolve:


1. Remove the Password Entity thus the answer entity is not required.
2. Removed the degree and faculty attributes to account for the redundancy issues


### Final Design:


#### Business Rules:
1. A user can register one and only one account, an account can only be registered under one and only one user.

#### Final ERD:

![Figure 2](https://drive.google.com/uc?export=view&id=1L5_jcxksSwIqnhZjPzMCm_-WORHROJfF)

_**Figure 2**: Final ERD diagram_

# Sprint 2

### Procedures:


For the second sprint, our client requested that we modify our landing page to the newsfeed, where the user will be able to see posts as soon as they log into their profile. We will be adding the following functionalities:
* Like
* Comment
* Share
* Post
* Follow 

### Business Rules:

* 1. A user can register one and only one account, an account can only be registered under one and only one user
* 2. A user can post zero to many posts on their timeline, a post can belong to one and only one user.
* 3. A post can have zero to many comments, a comment can belong to one and only one post.
* 4. A user can follow zero to many users, and follow can belong to one and only one user.


### Initial ERD:


![Figure 3](https://drive.google.com/uc?export=view&id=1Kc4G72kvBpack8kyRJUMTAtgFjrjSieJ)

_**Figure 3**: Initial ERD diagram_

#### Initial development issues:

* When a user shares a poster we need to keep track of the original poster
* When a user shares a text post and adds their own caption, we need a field that keeps track of the caption


#### Initial development resolve:

* We will add an entity that will keep track of whether the post is from the original user or shared
* We will add a field on the POST entity to store captions


### Updated Business Rules:

* A user can register one and only one account, an account can only be registered under one and only one user
* A user can post zero to many posts on their timeline, a post can belong to one and only one user.
* A post can have zero to many comments, a comment can belong to one and only one post.
* A shared post can be traced back to one of the original posts, the original post can be shared or never shared

### Final ERD:


![Figure 4](https://drive.google.com/uc?export=view&id=1cUtwR58eDt__G-9SbODpLvlDQOp7Ig9b)

_**Figure 4**: Final ERD diagram_

# Sprint 4: final Database Design

From the above sprints, the database was already finalised as most of the client requirements were met for the purpose of the backend.
So this is how the finalised database in terms of the SQL server:

![Figure 5](https://drive.google.com/uc?export=view&id=1x5c2qAV4Ju1s9YbX2dS_7ac_P8nUVR3z)

_**Figure 5**: Final ERD diagram as per Business Rules_


