# Create company
- endpoint: `/api/company/create`
- method: `POST`

**request body sample**
```js
{
    "name": "Test Company", // required
    "logoImg": "https://logoimg",
    "themeColors": {     //required
        "primary": "primary",
        "secondary": "secondary",
        "tertiary": "tertiary"

    }

}
```
