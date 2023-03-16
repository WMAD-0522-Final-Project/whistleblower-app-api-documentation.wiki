# Sign up
- endpoint: `/api/auth/signup`
- method: `POST`

**note**
- password must contain at least one `uppercase, number, special charactar
`
  
**request body sample**
```json
{   
    "email": "test3@gmail.com",
    "password": "Hvfbgn@!vfbfhjyy3545",
    "firstName": "Yuya",
    "lastName": "Satake"
}
```

**response body sample**
```json

{
    "message": "New user registered successfully!",
    "user": {
        "email": "test3@gmail.com",
        "firstName": "Yuya",
        "lastName": "Satake",
        "_id": "64138b205ba0824a20bb5cf3",
        "createdAt": 1679002400137,
        "updatedAt": 1679002400142,
        "__v": 0
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2NDEzOGIyMDViYTA4MjRhMjBiYjVjZjMiLCJpYXQiOjE2NzkwMDI0MDAsImV4cCI6MTY5NjI4MjQwMH0.YLaSYklsaWS37iQ7B3ehSiaX0zUy9VNLPFJpV8LH3vM"
}

```

# Log in
- endpoint: `/api/auth/login`
- method: `POST`

**request body sample**
```json
{
    "email": "test3@gmail.com",
    "password": "Hvfbgn@!vfbfhjyy3545"
}

```

**response body sample**
```json
{
    "message": "User logged in successfully!",
    "user": {
        "_id": "64138b205ba0824a20bb5cf3",
        "email": "test3@gmail.com",
        "firstName": "Yuya",
        "lastName": "Satake",
        "createdAt": 1679002400137,
        "updatedAt": 1679002400142,
        "__v": 0
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2NDEzOGIyMDViYTA4MjRhMjBiYjVjZjMiLCJpYXQiOjE2NzkwMDI2MDcsImV4cCI6MTY5NjI4MjYwN30.tNrLeZJImgXCmp8TYZQWOe3ZnSQ-fLDFgGksO7td1Dg"
}
```
