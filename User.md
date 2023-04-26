**note**
- authorization header is required for this endpoints

# Create new user
- endpoint: `/api/user/create`
- method: `POST`

**note**
- password must have at least
  -  8 character
  -  1 special character
  -  1 upper case character
  -  1 number
  

- provide permission when user's role is `admin`
- `userManagement` permission is needed to access this api

**request body sample**
```json
{   
    "email": "newAdminUser@gmail.com",
    "password": "Hvfbgn@!vfbfhjyy3545",
    "firstName": "Test",
    "lastName": "NewAdminUser",
    "role": "admin",
    "permissions":["systemAdministrator"],
    "departmentId": "642df1a7dfcc84e1ea98c865"
}
```
# Get user list
- endpoint: `/api/user/list?role=`
- `GET`

**note**
- provide `role` as query parameters. options are as follows
  - general
  - admin

**response body sample**
```json
{
    "users": [
        {
            "_id": "641def75d0f336b5dbaa4afd",
            "email": "updatedUser@gmail.com",
            "firstName": "updatedFirstName",
            "lastName": "updatedLastName",
            "__v": 3,
            "profileImg": "http://res.cloudinary.com/ditucvfmr/image/upload/v1680570859/whistleblower/user/641def75d0f336b5dbaa4afd.png",
            "departmentId": "642deea549cc00dadcf2af63",
            "permissions": [
                {
                    "_id": "642b7145f41bac27cd721cba",
                    "name": "systemManagement"
                },
                {
                    "_id": "642b7145f41bac27cd721cbb",
                    "name": "caseManagement"
                }
            ],
            "department": {
                "_id": "642deea549cc00dadcf2af63",
                "name": "department2"
            }
        },
        {
            "_id": "642e1205427307a582c9a2a0",
            "email": "newAdminUser2@gmail.com",
            "firstName": "Test",
            "lastName": "NewAdminUser",
            "departmentId": "642df1a7dfcc84e1ea98c865",
            "__v": 0,
            "permissions": [
                {
                    "_id": "642b7145f41bac27cd721cba",
                    "name": "systemManagement"
                }
            ],
            "department": {
                "_id": "642df1a7dfcc84e1ea98c865",
                "name": "department1",
                "__v": 0
            }
        }
    ]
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
            "_id": "642e1205427307a582c9a2a0",
            "companyId": "641deedb79eda92774f093c6",
            "email": "newAdminUser2@gmail.com",
            "password": "$2a$10$ct2GvBvzNwWMkxPxpShAs.fNTjGNRWWSkHwZmVMOwZDy7FYAt7NSi",
            "firstName": "Test",
            "lastName": "NewAdminUser",
            "permissions": [
                {
                    "_id": "642b7145f41bac27cd721cba",
                    "name": "systemAdministrator"
                }
            ],
            "createdAt": 1680740869979,
            "updatedAt": 1680740869983,
            "__v": 0,
            "role": {
                "_id": "642b66d9f41bac27cd721cb6",
                "name": "admin"
            },
            "department": 
                {
                    "_id": "642df1a7dfcc84e1ea98c865",
                    "name": "department1",
                    "__v": 0
                }
            
        }
    
}
```
# Get user who contacted to admin
- endpoint: `/api/user/contacted/list?page=`
- method: `GET`

**note**
- provide `page` number you want to get as query params. Rules are as follows.
  - index of pages start 0
  - if omitted, returns fist page
  - each page contains `15` users(could be change)


**response body sample**
```json
{
    "users": [
        {
            "_id": "642e08ab3ad6faac8b8a210d",
            "email": "sata.yu.7878@gmail.com",
            "firstName": "Test",
            "lastName": "NewAdminUser"
        },
        {
            "_id": "642e08ab3ad6faac8b8fghgf",
            "email": "sata.yu.78782@gmail.com",
            "firstName": "Test2",
            "lastName": "NewAdminUser2"
        }
    ]
}
```


# Update user info
- endpoint: `/api/user/:userId/info/update`
- method: `PUT`

**note**
- send data which only you want to change 
- `userManagement` permission is needed to access this api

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

**note**
- password must have at least
  -  8 character
  -  1 special character
  -  1 upper case character
  -  1 number
  
- `userManagement` permission is needed to access this api

**request body sample**
```json
{
   "password": "fgdffght#fbfDFG78"
}
```

# Update user profile image
- endpoint: `/api/user/:userId/info/profileImg/update`
- method: `PUT`

**note**
- `userManagement` permission is needed to access this api

**request body**

Send file using FormData

key: `userProfileImg`

# Delete user
- endpoint: `/api/user/:userId/delete`
- method: `DELETE`

**note**
- `userManagement` permission is needed to access this api
