## ScheduledEventInviteesClient
Client used for accessing a Scheduled Event's Invitee resource data

***Parameters***
* **token (Token)** - Access Token that can be retrieved using the OAuthClient
* **scheduledEventUuid (string)** - UUID of Scheduled Event

***Example Usage***
```typescript
const oauthClient = new OAuthClient(clientId, clientSecret)
const token = oauthClient.token({...})

const scheduledEventUuid = '<scheduled_event_uuid>'

const client = new ScheduledEventInviteesClient(token, scheduledEventUuid)
```

### Method Signatures

- `async get(uuid: string): Promise<Invitee>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get Event Invitee](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1scheduled_events~1%7Bevent_uuid%7D~1invitees~1%7Binvitee_uuid%7D/get)**
```typescript
/**
  * Returns the Invitee (person invited to the event) associated with the specified UUID
  * @param uuid - UUID of Invitee
  */
async get(uuid: string): Promise<Invitee>

type Invitee = {
  uri: string
  email: string
  name: string
  status: InviteeStatus
  questionsAndAnswers: QuestionAndAnswer[]
  timezone: string
  event: string
  createdAt: Date
  updatedAt: Date
  tracking: {
    utmCampaign: string
    utmSource: string
    utmMedium: string
    utmContent: string
    utmTerm: string
    salesforceUuid: string
  }
  textReminderNumber: string
  rescheduled: boolean
  oldInvitee: string
  newInvitee: string
  cancelUrl: string
  rescheduleUrl: string
}

enum InviteeStatus {
  Active = 'active',
  Canceled = 'canceled'
}

type QuestionAndAnswer = {
  question: string
  answer: string
  position: number
}
```

- `async list(options: InviteeOptions = {}): Promise<InviteeList>`
> Please refer to Calendly's v2 API documentation for more details:
> **[List Event Invitees](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1scheduled_events~1%7Buuid%7D~1invitees/get)**
```typescript
/**
  * Returns a list of Invitees
  */
async list(options: InviteeOptions = {}): Promise<InviteeList>

type InviteeOptions = {
  count?: number
  email?: string
  pageToken?: string
  sort?: InviteeSort
  status?: InviteeStatus
}

type InviteeList = {
  collection: Invitee[]
  pagination: Pagination
}

type Pagination = {
  count: number,
  nextPage: string
}
```