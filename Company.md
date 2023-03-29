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
    "company": {
        "themeColors": {
            "primary": "primary",
            "secondary": "secondary",
            "tertiary": "tertiary"
        },
        "_id": "641deedb79eda92774f093c6",
        "name": "Test Company",
        "logoImg": "http://res.cloudinary.com/ditucvfmr/image/upload/v1680113257/whistleblower/company/641deedb79eda92774f093c6.png",
        "__v": 0
    }
}
```

# Update company info
- endpoint: `/api/company/info/update`
- method: `PUT`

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

**request body**

Send file using FormData
- key: `companyLogo`
