# Schema
The final schema should be something like this:


## Collections

### Users
**Document:** username
- `timestamp`: `timestamp`  
- `username`: `string`  
- `auth_info`: `idk` 
- `rooms`: `reference[]`

### Rooms
**Document:** Auto Generate  
- `name`: `string`  
- `timestamp`: `timestamp`
- `users`: `reference[]`

    **Sub Collection**

      **Document:** Auto Generate  

      - `message`: `string`  
      - `timestamp`: `timestamp`
      - `sender`: `reference`

