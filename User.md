# Create new user
- endpoint: `/api/user/create`
- method: `POST`

**request body sample**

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
                    "name": "general"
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
    "departmentId": "642deea549cc00dadcf2af63" 
   
}
```

# Update user password
- endpoint: `/api/user/:userId/password/update`
- method: `PUT`

**request body sample**

# Update user profile image
- endpoint: `/api/user/:userId/profileImg/update`
- method: `PUT`

**request body**

Send file using FormData

key: `userProfileImg`

# Update user role
- endpoint: `/api/user/:userId/role/update`
- method: `PUT`

**request body sample**
```json
{
    "role": "general"

}
```

# Update user permission
- endpoint: `/api/user/:userId/permission/update`
- method: `PUT`

**request body sample**

```json
{
    "permissions": ["systemAdministrator", "caseManagement"]

}
```

# Delete user
- endpoint: `/api/user/:userId/delete`
- method: `DELETE`
