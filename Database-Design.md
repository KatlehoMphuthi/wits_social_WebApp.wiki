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

