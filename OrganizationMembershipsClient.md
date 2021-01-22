## OrganizationMembershipsClient
Client used for accessing Organization Membership resource data

***Parameters***
* **token (Token)** - Access Token that can be retrieved using the OAuthClient

***Example Usage***
```typescript
const oauthClient = new OAuthClient(clientId, clientSecret)
const token = oauthClient.token({...})

const client = new OrganizationMembershipsClient(token)
```

### Method Signatures
- `async delete(uuid: string): Promise<void>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Remove User from Organization](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1organization_memberships~1%7Buuid%7D/delete)**
```typescript
/**
  * Deletes the Organization Membership associated with the specified UUID
  * @param uuid -- UUID of Organization Membership
  * 
  * This action will effectively remove a user from an organization and will require the 
  * authenticated user to have admin privileges.  If the Organization Membership is tied 
  * to the organization owner, it cannot be deleted.
  */
async delete(uuid: string): Promise<void>
```

- `async get(uuid: string): Promise<OrganizationMembership>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get Organization Membership](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1organization_memberships~1%7Buuid%7D/get)**
```typescript
/**
  * Returns the Organization Membership associated with the specified UUID
  * @param uuid - UUID of Organization Membership
  */
async get(uuid: string): Promise<OrganizationMembership>

type OrganizationMembership = {
  uri: string
  role: OrganizationRole
  user: User
  organization: string
  updatedAt: Date
  createdAt: Date
}

enum OrganizationRole {
  Admin = 'admin',
  Owner = 'owner',
  User = 'user'
}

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

- `async list(options: OrganizationMembershipOptions): Promise<OrganizationMembershipList>`
> Please refer to Calendly's v2 API documentation for more details:
> **[List Organization Memberships](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1organization_memberships/get)**
```typescript
/**
  * Returns a list of Organization Memberships
  */
async list(options: OrganizationMembershipOptions): Promise<OrganizationMembershipList>

type OrganizationMembershipOptions = {
  organization?: string
  user?: string,
  count?: number,
  email?: string,
  pageToken?: string
}

type OrganizationMembershipList = {
  collection: OrganizationMembership[]
  pagination: Pagination
}

type Pagination = {
  count: number,
  nextPage: string
}
```