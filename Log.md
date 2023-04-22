**note**

 `Authorization header` is necessary for this endpoint


# Get logs list
- endpoint: `/api/log/list?page=`
- method: `GET`

**note**
- provide `page` number you want to get as query params. Rules are as follows.
  - index of pages start 0
  - if omitted, returns fist page
  - each page contains `25` logs(could be change)


**response body sample**
```json
{
    "logs": [
        {
            "_id": "644337d106ba8c1886f7ef67",
            "content": "Test NewAdminUser changed status of claim(id: 644321fc2607d0e57532e52a) from inProcess to inProcess",
            "createdAt": 1682126801977
        },
        {
            "_id": "644337d306ba8c1886f7ef6d",
            "content": "Test NewAdminUser changed status of claim(id: 644321fc2607d0e57532e52a) from inProcess to inProcess",
            "createdAt": 1682126803243
        },
        {
            "_id": "644337d406ba8c1886f7ef73",
            "content": "Test NewAdminUser changed status of claim(id: 644321fc2607d0e57532e52a) from inProcess to inProcess",
            "createdAt": 1682126804454
        },
        {
            "_id": "644337f549db1f369aca5971",
            "content": "Test NewAdminUser changed status of claim(id: 644321fc2607d0e57532e52a) from inProcess to inProcess",
            "createdAt": 1682126837975
        }
    ]
}
```
