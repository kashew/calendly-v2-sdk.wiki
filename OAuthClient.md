## OAuthClient
Client used for making various calls concerning OAuth.

This client cannot handle the various front-end calls that needs to happen in order to get a code, but once you have a code, this client can handle the exchange for an access token along with subsequent refresh calls.

***Parameters***
* **clientId (string)** - Client ID provided by Calendly
* **clientSecret (string)** - Client Secret provided by Calendly

***Example Usage***

```typescript
/**
 * Your Client ID and Client Secret are unique to you and should have been
 * provided when you requested access to Calendly's v2 API.
 */
const clientId = '<my_client_id>'
const clientSecret = '<my_client_secret>'

const client = new OAuthClient(clientId, clientSecret)
```

### Method Signatures

- `async token(options: TokenOptions) : Promise<Token>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get Access Token](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/oauth.yaml/paths/~1oauth~1token/post)**

```typescript
/**
 * Retrieve access token for use with accessing Calendly resources on behalf of
 * an authenticated user
 * 
 * Access tokens expire after 2 hours.  Refresh tokens do not expire until they
 * are used.
 */
async token(options: TokenOptions) : Promise<Token>

type TokenOptions = {
  code?: string
  grantType: GrantType
  redirectUri?: string
  refreshToken?: string
}

// Supported OAuth Grant Types
enum GrantType {
  AuthorizationCode = 'authorization_code',
  RefreshToken = 'refresh_token'
}

type Token = {
  accessToken: string,
  createdAt: Date,
  expiresIn: number,
  organization: string,
  owner: string,
  refreshToken: string,
  scope: string,
  tokenType: string
}
```

- `async introspect(token: string): Promise<IntrospectResponse>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Introspect Access/Refresh Token](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/oauth.yaml/paths/~1oauth~1introspect/post)**
```typescript
/**
  * Introspect an access/refresh token
  * @param token - Can be either an Access Token or a Refresh Token
  */
async introspect(token: string): Promise<IntrospectResponse>

type IntrospectResponse = {
  active: boolean
  clientId: string
  expiresAt: Date
  issuedAt: Date
  organization: string
  owner: string
  scope: string
  tokenType: string
}
```

- `async revoke(token: string): Promise<void>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Revoke Access/Refresh Token](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/oauth.yaml/paths/~1oauth~1revoke/post)**
```typescript
/**
  * Revoke an access/refresh token
  * @param token - Can be either an Access Token or a Refresh Token
  */
async revoke(token: string): Promise<void>
```