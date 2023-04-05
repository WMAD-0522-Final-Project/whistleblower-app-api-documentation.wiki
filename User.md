# Create new user
- endpoint: `/api/user/create`
- method: `POST`

**note**
- provide permission when user's role is `admin`

**request body sample**
```json
{   
    "email": "newAdminUser@gmail.com",
    "password": "Hvfbgn@!vfbfhjyy3545",
    "firstName": "Test",
    "lastName": "NewAdminUser",
    "role": "admin",
    "permissions":["systemAdministrator"]
   
}
```

# Get user info
- endpoint: `/api/user/:userId/info`
- method: `GET`

**response body sample**
```json
{
    "user": 
        {
            "_id": "642b8b42690f55c9e51ed8c4",
            "companyId": "641deedb79eda92774f093c6",
            "email": "newUser@gmail.com",
            "firstName": "Test",
            "lastName": "NewUser",
            "createdAt": 1680575298099,
            "updatedAt": 1680575753258,
            "__v": 1,
            "role":
                {
                    "_id": "642b66d9f41bac27cd721cb5",
                    "name": "admin"
                }
           ,
            "permissions": [
                {
                    "_id": "642b7145f41bac27cd721cba",
                    "name": "systemAdministrator"
                }
            ]
        }
    
}
```
# Update user info
- endpoint: `/api/user/:userId/info/update`
- method: `PUT`

**note**
- send data which only you want to change 

**request body sample**
```json
{
    "email": "updatedUser@gmail.com",
    "firstName": "updatedFirstName",
    "lastName": "updatedLastName",
    "departmentId": "642deea549cc00dadcf2af63",
    "permissions": ["systemAdministrator","caseManagement"],
    "role": "admin"
   
}
```

# Update user password
- endpoint: `/api/user/:userId/password/update`
- method: `PUT`

**request body sample**
```json
{
   "password": "fgdffght#fbfDFG78"
}
```

# Update user profile image
- endpoint: `/api/user/:userId/profileImg/update`
- method: `PUT`

**request body**

Send file using FormData

key: `userProfileImg`

# Delete user
- endpoint: `/api/user/:userId/delete`
- method: `DELETE`
