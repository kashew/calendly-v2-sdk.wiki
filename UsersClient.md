## UsersClient
Client used for accessing User resource data

***Parameters***
* **token (Token)** - Access Token that can be retrieved using the OAuthClient

***Example Usage***
```typescript
const oauthClient = new OAuthClient(clientId, clientSecret)
const token = oauthClient.token({...})

const client = new UsersClient(token)
```

### Method Signatures
- `async get(uuid: string): Promise<User>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get User](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1users~1%7Buuid%7D/get)**
```typescript
/**
  * Returns the User associated with the specified UUID
  * @param uuid - UUID of User
  */
async get(uuid: string): Promise<User>

type User = {
  avatarUrl: string
  createdAt: Date
  email: string
  name: string
  schedulingUrl: string
  slug: string
  timezone: string
  updatedAt: Date
  uri: string
}
```

- `async me(): Promise<User>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get Current User](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1users~1me/get)**
```typescript
/**
  * Returns the User associated with the Authenticated User
  */
async me(): Promise<User>

type User = {
  avatarUrl: string
  createdAt: Date
  email: string
  name: string
  schedulingUrl: string
  slug: string
  timezone: string
  updatedAt: Date
  uri: string
}
```