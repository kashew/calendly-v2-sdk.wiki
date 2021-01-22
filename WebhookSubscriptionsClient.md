## WebhookSubscriptionsClient
Client used for accessing Webhook Subscription resource data

***Parameters***
* **token (Token)** - Access Token that can be retrieved using the OAuthClient

***Example Usage***
```typescript
const oauthClient = new OAuthClient(clientId, clientSecret)
const token = oauthClient.token({...})

const client = new WebhookSubscriptionsClient(token)
```

### Method Signatures
- `async create(options: WebhookSubscriptionCreateOptions): Promise<WebhookSubscription>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Create Webhook Subscription](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1webhook_subscriptions/post)**
```typescript
/**
  * Creates a new Webhook Subscription
  */
async create(options: WebhookSubscriptionCreateOptions): Promise<WebhookSubscription>

type WebhookSubscriptionCreateOptions = {
  url: string
  events: WebhookSubscriptionEvent[]
  organization: string
  user?: string
  scope: WebhookSubscriptionScope
}

type WebhookSubscription = {
  uri: string
  callbackUrl: string
  createdAt: Date
  updatedAt: Date
  retryStartedAt: Date
  state: WebhookSubscriptionState
  events: WebhookSubscriptionEvent[]
  scope: WebhookSubscriptionScope
  organization: string
  user: string
  creator: string
}

enum WebhookSubscriptionEvent {
  InviteeCreated = 'invitee.created',
  InviteeCanceled = 'invitee.canceled'
}

enum WebhookSubscriptionScope {
  Organization = 'organization',
  User = 'user'
}

enum WebhookSubscriptionState {
  Active = 'active',
  Disabled = 'disabled'
}
```

- `async delete(uuid: string): Promise<void>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Delete Webhook Subscription](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1webhook_subscriptions~1%7Bwebhook_uuid%7D/delete)**
```typescript
/**
  * Deletes the Webhook Subscription associated with the specified UUID
  * @param uuid - UUID of Webhook Subscription
  */
async delete(uuid: string): Promise<void>
```

- `async get(uuid: string): Promise<WebhookSubscription>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get Webhook Subscription](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1webhook_subscriptions~1%7Bwebhook_uuid%7D/get)**
```typescript
  /**
   * Returns the Webhook Subscription associated with the specified UUID
   * @param uuid - UUID of Webhook Subscription
   */
async get(uuid: string): Promise<WebhookSubscription>

type WebhookSubscription = {
  uri: string
  callbackUrl: string
  createdAt: Date
  updatedAt: Date
  retryStartedAt: Date
  state: WebhookSubscriptionState
  events: WebhookSubscriptionEvent[]
  scope: WebhookSubscriptionScope
  organization: string
  user: string
  creator: string
}

enum WebhookSubscriptionEvent {
  InviteeCreated = 'invitee.created',
  InviteeCanceled = 'invitee.canceled'
}

enum WebhookSubscriptionScope {
  Organization = 'organization',
  User = 'user'
}

enum WebhookSubscriptionState {
  Active = 'active',
  Disabled = 'disabled'
}
```

- `async list(options: WebhookSubscriptionOptions): Promise<WebhookSubscriptionList>`
> Please refer to Calendly's v2 API documentation for more details:
> **[List Webhook Subscriptions](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1webhook_subscriptions/get)**
```typescript
/**
  * Returns a list of Webhook Subscriptions
  */
async list(options: WebhookSubscriptionOptions): Promise<WebhookSubscriptionList>

type WebhookSubscriptionOptions = {
  organization: string
  scope: WebhookSubscriptionScope
  count?: number
  pageToken?: string
  sort?: WebhookSubscriptionSort
  user?: string
}

enum WebhookSubscriptionScope {
  Organization = 'organization',
  User = 'user'
}

enum WebhookSubscriptionSort {
  CreatedAtAscending = 'created_at:asc',
  CreatedAtDescending = 'created_at:desc'
}

type WebhookSubscriptionList = {
  collection: WebhookSubscription[]
  pagination: Pagination
}

type Pagination = {
  count: number,
  nextPage: string
}
```