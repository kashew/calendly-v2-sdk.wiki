## ScheduledEventsClient
Client used for accessing Scheduled Event resource data

***Parameters***
* **token (Token)** - Access Token that can be retrieved using the OAuthClient

***Example Usage***
```typescript
const oauthClient = new OAuthClient(clientId, clientSecret)
const token = oauthClient.token({...})

const client = new ScheduledEventsClient(token)
```

### Method Signatures
- `async get(uuid: string): Promise<ScheduledEvent>`
> Please refer to Calendly's v2 API documentation for more details:
> **[Get Event](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1scheduled_events~1%7Buuid%7D/get)**
```typescript
/**
  * Returns the Scheduled Event associated with the specified UUID
  * @param uuid - UUID of Scheduled Event
  */
async get(uuid: string): Promise<ScheduledEvent>

type ScheduledEvent = {
  uri: string
  name: string
  status: ScheduledEventStatus
  startTime: Date
  endTime: Date
  eventType: string
  location: MeetingLocation
  inviteesCounter: InviteesCounter
  createdAt: Date
  updatedAt: Date
  eventMemberships: EventMembership[]
}

enum ScheduledEventStatus {
  Active = 'active',
  Canceled = 'canceled'
}

type MeetingLocation =
  | InPersonMeeting
  | OutboundCall
  | InboundCall
  | GoogleConference
  | ZoomConference
  | GoToMeetingConference
  | MicrosoftTeamsConference
  | CustomLocation
  | InviteeSpecifiedLocation

type InviteesCounter = {
  total: number
  active: number
  limit: number
}

type EventMembership = {
  user: string
}
```

- `async list(options: ScheduledEventOptions): Promise<ScheduledEventList>`
> Please refer to Calendly's v2 API documentation for more details:
> **[List Events](https://calendly.stoplight.io/docs/api-docs/reference/calendly-api/openapi.yaml/paths/~1scheduled_events/get)**
```typescript
/**
  * Returns a list of Scheduled Events
  * 
  * * Pass `organization` parameter to return events for that organization
  *   (requires admin/owner privilege)
  * * Pass `user` parameter to return events for a specific User
  */
async list(options: ScheduledEventOptions): Promise<ScheduledEventList>

type ScheduledEventOptions = {
  organization?: string
  user?: string
  count?: number
  inviteeEmail?: string
  maxStartTime?: Date
  minStartTime?: Date
  pageToken?: string
  sort?: ScheduledEventSort
  status?: ScheduledEventStatus
}

enum ScheduledEventSort {
  StartTimeAscending = 'start_time:asc',
  StartTimeDescending = 'start_time:desc'
}

enum ScheduledEventStatus {
  Active = 'active',
  Canceled = 'canceled'
}

type ScheduledEventList = {
  collection: ScheduledEvent[]
  pagination: Pagination
}

type Pagination = {
  count: number,
  nextPage: string
}
```