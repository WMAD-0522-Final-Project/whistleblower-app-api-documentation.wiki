**note**
- authorization header is required for this endpoints

# Create company
- endpoint: `/api/company/create`
- method: `POST`

**note**
- `name`,`themeColors` fields are required.

**request body sample**
```json
{
    "name": "Test Company", 
    "logoImg": "https://logoimg",
    "themeColors": {   
        "primary": "primary",
        "secondary": "secondary",
        "tertiary": "tertiary"

    }

}
```

# Get company info
- endpoint: `/api/company/info`
- method: `GET`

**response body sample**
```json
{
    "company": 
        {
            "_id": "641deedb79eda92774f093c6",
            "name": "updated name",
            "logoImg": "http://res.cloudinary.com/ditucvfmr/image/upload/v1680113257/whistleblower/company/641deedb79eda92774f093c6.png",
            "themeColors": {
                "primary": "primary",
                "secondary": "updated secondary color",
                "tertiary": "tertiary"
            },
            "__v": 0,
            "departments": [
                {
                    "_id": "642deea549cc00dadcf2af63",
                    "name": "department2"
                },
                {
                    "_id": "642df1a7dfcc84e1ea98c865",
                    "name": "department1",
                    "__v": 0
                }
            ]
        }
    
}
```

# Update company info
- endpoint: `/api/company/info/update`
- method: `PUT`

**note**
- `systemManagement` permission is needed to access this api

**request body sample**\
Send information only you want to change
```json
{
    "name": "updated name",
    "themeColors": {
        "secondary": "updated secondary color"
    }
}
```



# Update company logo
- endpoint: `/api/company/logo/update`
- method: `PUT`

**note**
- `systemManagement` permission is needed to access this api

**request body**

Send file using FormData
- key: `companyLogo`

# Add department
- endpoint: `/api/company/department/create`
- method: `POST`

**note**
- `systemManagement` permission is needed to access this api

**request body sample**
```json
{
   "name": "newDepartment" 
}
```

# Update department
- endpoint: `/api/company/department/update`
- method: `PUT`

**note**
- `systemManagement` permission is needed to access this api

**request body sample**
```json
{
   "departments": [
         {
             "name": "department1"
         },
         {
             "name": "department2"
         },
         {
             "name": "department3"
         },
         {
             "name": "department4"
         }
    
 
    ]
}
```


# Delete department
- endpoint: `/api/company/department/delete`
- method: `DELETE`

**note**
- `systemManagement` permission is needed to access this api

**request body sample**
```json
{
    "name": "department"
}
```


