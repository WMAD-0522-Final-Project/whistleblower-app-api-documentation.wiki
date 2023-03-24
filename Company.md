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
