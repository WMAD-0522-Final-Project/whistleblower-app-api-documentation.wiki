**note**

`Authorization header` is necessary for this endpoint


# Get claim list
- endpoint: `api/claim/list?status=`
- method: `GET`

**note**
- provide claim status you want to get as query string as follows(if omit, get back all claim)
  - unHandled 
  - inProgress
  - done
  - archived

- inChargeAdmin's profile img is not included in response if inChargeAdmin does not have profileImg

**response body sample**

```json
{
    "claims": [
        {
            "_id": "6418de2add65bb4f36042505",
            "title": "test claim1",
            "createdAt": 1679351338004,
            "inChargeAdmins": [
                {
                    "_id": "64138b205ba0824a20bb5cf3",
                    "firstName": "Yuya",
                    "lastName": "Satake"
                    "profileImg": "http://~"
                },
                {
                    "_id": "6418f56c6315d48db0698d68",
                    "firstName": "Test",
                    "lastName": "User2"
                }
            ]
         "labels": [
               {
                     "name": "label5",
                     "color": "color",
                     "_id": "6449725e24a51cd7e66ce161",
               }
           ]
        }
    ]
}

```

# Get claim detail
- endpoint: `api/claim/:claimId/detail`
- method: `GET`

**note**
- inChargeAdmin's profile img is not included in response if inChargeAdmin does not have profileImg
- `reportViewing` permission is needed to access this api

**response body sample**
```json
{
    "claim": 
        {
            "_id": "6418de2add65bb4f36042505",
            "title": "test claim1",
            "body": "body1",
            "status": "inProcess",
            "categories": [{"name": "category1"}],
            "hasNewComment": false,
            "labels": [{"name": "label1","color":"color1"}],
            "createdAt": 1679351338004,
            "updatedAt": 1679357313674,
            "__v": 2,
            "inChargeAdmins": [
                {
                    "_id": "64138b205ba0824a20bb5cf3",
                    "firstName": "Yuya",
                    "lastName": "Satake",
                    "profileImg": "http://~"
                },
                {
                    "_id": "6418f56c6315d48db0698d68",
                    "firstName": "Test",
                    "lastName": "User2",
                    "profileImg": "http://~"
                }
            ]
        }
    
}
```

# Create claim
- endpoint: `api/claim/create`
- method: `POST`

**request body sample**
```js
{
    "title": "test claim1", // required
    "body": "body1", //required
    "category": []

}
```

**response body sample**
```json
{
    "message": "New claim created successfully!",
    "claim": {
        "inChargeAdminIds": [],
        "title": "test claim1",
        "body": "body1",
        "status": "unHandled",
        "categories": [],
        "hasNewComment": false,
        "labels": [],
        "_id": "6418de2add65bb4f36042505",
        "createdAt": 1679351338004,
        "updatedAt": 1679351338008,
        "__v": 0
    }
}
```


# Change claim status
- endpoint: `api/claim/:claimId/changeStatus`
- method: `PUT`

**note**
- `caseManagement` permission is needed to access this api

**request body sample**
```json
{
    "status": "inProcess"
}
```

**response body sample**
```json
{
    "message": "Claim status updated successfully!",
    "claim": {
        "_id": "6418de2add65bb4f36042505",
        "title": "test claim1",
        "body": "body1",
        "status": "inProcess",
        "categories": [],
        "hasNewComment": false,
        "labels": [],
        "createdAt": 1679351338004,
        "updatedAt": 1679353388850,
        "__v": 1,
        "inChargeAdmins": [
            "64138b205ba0824a20bb5cf3"
        ]
    }
```


# Assign admins who are in charge of the claim
- endpoint: `api/claim/:claimId/assign`
- method: `PUT`

**note**
- `caseManagement` permission is needed to access this api

**response body sample**
```json
{
    "message": "Claim's assigned admin changed successfully!",
    "inChargeAdmins": [
        "64138b205ba0824a20bb5cf3"
    ]
}
```

# Change label for claim
- endpoint: `/api/claim/:claimId/changeLabel`
- method: `PUT`

**note**
- `caseManagement` permission is needed to access this api

**request body sample**
```json
{
    "labels": ["641dfc265c9c324f6e04a980"]
}
```

# Label
## Get label
- endpoint: `api/claim/label/list`
- method: `GET`

**response body sample**
```json
{
    "labels": [
        {
            "_id": "641def92d0f336b5dbaa4b01",
            "name": "label1",
            "companyId": "641deedb79eda92774f093c6",
            "__v": 0
        },
        {
            "_id": "641dfc265c9c324f6e04a980",
            "name": "label2",
            "companyId": "641deedb79eda92774f093c6",
            "__v": 0
        },
        {
            "_id": "641dfc2a5c9c324f6e04a983",
            "name": "label3",
            "companyId": "641deedb79eda92774f093c6",
            "__v": 0
        }
    ]
}
```

## Find label
- endpoint: `api/claim/label/find?keyword=`
- method: `GET`

**note**
- provide keyword as query params

**response body sample**
```json
{
    "labels": [
        {
            "_id": "641def92d0f336b5dbaa4b01",
            "name": "label1",
            "companyId": "641deedb79eda92774f093c6",
            "__v": 0
        }
    ]
}
```

## Create label
- endpoint: `api/claim/label/create`
- method: `POST`

**note**
- `caseManagement` permission is needed to access this api

**request body sample**
```json
{
    "name": "label3"
}
```

## Update label
- endpoint: `api/claim/label/:labelId/update`
- method: `PUT`

**note**
- `caseManagement` permission is needed to access this api

**request body sample **
```json
{
    "name": "updated-label"
}
```


## Delete label
- endpoint: `api/claim/label/:labelId/delete`
- method: `DELTE`

**note**
- `caseManagement` permission is needed to access this api


# Category
## Get categories
- endpoint: `api/claim/category/list`
- method: `GET`

**response body sample**
```json
{
    "categories": [
        {
            "_id": "641dfc165c9c324f6e04a977",
            "name": "category1",
            "__v": 0
        },
        {
            "_id": "641dfc1c5c9c324f6e04a97a",
            "name": "category2",
            "__v": 0
        },
        {
            "_id": "641dfc1f5c9c324f6e04a97d",
            "name": "category3",
            "__v": 0
        }
    ]
}
```


## Create category
- endpoint: `api/claim/category/list`
- method: `POST`

**note**
- `caseManagement` permission is needed to access this api

**request body sample**
```json
{
    "name": "category1"
    
}
```

## Update category
- endpoint: `api/claim/category/:categoryId/update`
- method: `PUT`

**note**
- `caseManagement` permission is needed to access this api

**request body sample**
```json
{
    "name": "category-updated"
}
```

## Delete category
- endpoint: `api/claim/category/:categoryId/delete`
- method: `DELETE`

**note**
- `caseManagement` permission is needed to access this api

# Message
## Get messages
- endpoint: `api/claim/:claimId/message/list`
- method: `GET`

**response body sample**
```json
{
    "messages": [
        {
            "_id": "641e09a308bbb151b6608f62",
            "claimId": "641dfe1d5c9c324f6e04a98d",
            "message": "this is sample message",
            "createdAt": 1679690147038,
            "updatedAt": 1679690147039,
            "__v": 0,
            "user": [
                {
                    "_id": "641def75d0f336b5dbaa4afd",
                    "firstName": "Test",
                    "lastName": "User"
                    "profileImg": "https://~" 
                }
            ]
        },
        {
            "_id": "641e09f308bbb151b6608f67",
            "claimId": "641dfe1d5c9c324f6e04a98d",
            "message": "this is sample message2",
            "createdAt": 1679690227014,
            "updatedAt": 1679690227014,
            "__v": 0,
            "user": [
                {
                    "_id": "641def75d0f336b5dbaa4afd",
                    "firstName": "Test",
                    "lastName": "User",
                    "profileImg": "https://~" 
                }
            ]
        }
    ]
}
```

## Create message
- endpoint: `api/claim/:claimId/message/create`
- method: `POST`

**request body sample**
```json
{
    "message": "this is sample message2"
}
```

## Change message read status (new message flag)
- endpoint: `api/claim/:claimId/message/changeReadStatus`
- method: `PUT` 

**request body sample**
```json
{
    "hasNewComment": true
}
```




