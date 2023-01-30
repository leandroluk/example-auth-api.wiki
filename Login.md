# Behavior

**As** an user \
**I want** to do login \
**To** get authentication tokens

# Description

To access the solution the user must be authenticated.

The solution identifies that is authenticated when sending the requests to API's with the header "Authorization" containing the word "Bearer" as a prefix followed by the access token.

```mermaid
graph TD
    r400([400 - Bad Request])
    r401([401 - Unauthorized])
    r403([403 - Forbidden])
    r200([200 - ok])
    s((start)) 
    -->|User| s01[Request to login]
    -->|API| s02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no| r400
    q01 -->|yes| q01y[Find &quotuser&quot by &quotemail&quot]
    --> q02{is found?}
    q02 -->|no| r401
    q02 -->|yes| q02y[Check if &quotuser&quot is active]
    --> q03{is active?}
    q03 -->|no| r403
    q03 -->|yes| q03y[Check if &quotpassword&quot is same]
    --> q04{is same?}
    q04 -->|no| r401
    q04 -->|yes| q04y[Save &quotuserAuth&quot]
    --> s05[Return &quotbearerAuth&quot]--> r200 
```

# Types

```typescript
interface Request {
  method: 'POST'
  body: {
    email: string
    password: string
  }
}
```

```typescript
interface Response {
  status: 200
  body: {
    type: 'Bearer'
    accessToken: string
    refreshToken: string
  }
}
```