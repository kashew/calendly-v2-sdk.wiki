## SchedulingLinksClient
Client used for accessing Scheduling Link resource data

***Parameters***
* **token (Token)** - Access Token that can be retrieved using the OAuthClient

***Example Usage***
```typescript
const oauthClient = new OAuthClient(clientId, clientSecret)
const token = oauthClient.token({...})

const client = new SchedulingLinksClient(token)
```

### Method Signatures
- `async create(options: SchedulingLinkCreateOptions): Promise<SchedulingLink>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Create Scheduling Link](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1scheduling_links/post)**
```typescript
/**
  * Creates a new Scheduling Link
  */
async create(options: SchedulingLinkCreateOptions): Promise<SchedulingLink>

type SchedulingLinkCreateOptions = {
  maxEventCount: 1,
  owner: string,
  ownerType: SchedulingLinkOwnerType
}

type SchedulingLink = {
  bookingUrl: string
  owner: string
  ownerType: SchedulingLinkOwnerType
}

enum SchedulingLinkOwnerType {
  EventType = 'EventType'
}
```