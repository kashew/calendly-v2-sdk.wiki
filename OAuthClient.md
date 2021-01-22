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

const client = new OAuthClient(clientId, clientSecret);
```

### Method Signatures

- `async token(options: TokenOptions) : Promise<Token>`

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
  code?: string         // Only needed when grant type is authorization_code
  grantType: GrantType  // OAuth grant type being used
  redirectUri?: string  // Redirect URI that you defined for your app
  refreshToken?: string // Only needed when grant type is refresh_token
}

// Supported OAuth Grant Types
enum GrantType {
  AuthorizationCode = 'authorization_code',
  RefreshToken = 'refresh_token'
}

type Token = {
  accessToken: string,  // Access Token
  createdAt: Date,      // Created At Date/Time
  expiresIn: number,    // Seconds until Expiration
  organization: string, // Organization URI
  owner: string,        // Owner (User URI)
  refreshToken: string, // Refresh Token
  scope: string,        // Scope
  tokenType: string     // Token Type
}
```

- `async introspect(token: string): Promise<IntrospectResponse>`
```typescript
/**
  * Introspect an access/refresh token
  * @param token - Can be either an Access Token or a Refresh Token
  */
async introspect(token: string): Promise<IntrospectResponse>

type IntrospectResponse = {
  active: boolean       // Is Token Active
  clientId: string      // Client ID
  expiresAt: Date       // Expires At Date/Time
  issuedAt: Date        // Issued At Date/Time
  organization: string  // Organization URI
  owner: string         // Owner (User URI)
  scope: string         // Scope
  tokenType: string     // Token Type
}
```

- `async revoke(token: string): Promise<void>`
```typescript
/**
  * Revoke an access/refresh token
  * @param token - Can be either an Access Token or a Refresh Token
  */
  async revoke(token: string): Promise<void>
```