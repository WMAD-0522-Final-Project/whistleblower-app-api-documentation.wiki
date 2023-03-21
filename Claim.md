**note**

`Authorization header` is necessary for this endpoint


# Get claim list
- endpoint: `api/claim/list?status=`
- method: `GET`

**note**
- provide claim status you want to get as query string as follows
  - unHandled (default. can omit)
  - inProcess
  - done
  - archived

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
        }
    ]
}

```

# Get claim detail
- endpoint: `api/claim/:claimId/detail`
- method: `GET`

**response body sample**
```json
{
    "claim": [
        {
            "_id": "6418de2add65bb4f36042505",
            "title": "test claim1",
            "body": "body1",
            "status": "inProcess",
            "categories": [],
            "hasNewComment": false,
            "labels": [{"name": "label1","color":"color1"}],
            "createdAt": 1679351338004,
            "updatedAt": 1679357313674,
            "__v": 2,
            "inChargeAdmins": [
                {
                    "_id": "64138b205ba0824a20bb5cf3",
                    "firstName": "Yuya",
                    "lastName": "Satake"
                },
                {
                    "_id": "6418f56c6315d48db0698d68",
                    "firstName": "Test",
                    "lastName": "User2"
                }
            ]
        }
    ]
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
    "labels": [],
    "categories": []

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
- endpoint: `api/claim/assign`
- method: `PUT`

**response body sample**
```json
{
    "message": "Claim's assigned admin changed successfully!",
    "inChargeAdmins": [
        "64138b205ba0824a20bb5cf3"
    ]
}
```

# Label
## Create label
- endpoint: `api/claim/label/create`
- method: `POST`
## Update label
- endpoint: `api/claim/label/update`
- method: `PUT`
## Delete label
- endpoint: `api/claim/label/delete`
- method: `DELTE`


# Message
## Create message
- endpoint: `api/claim/message/create`
- method: `POST`

## Update message
- endpoint: `api/claim/message/update`
- method: `PUT`

