## WebhookPayloadClient
Client used for accessing Webhook Subscription resource data

> More details about this client can be found on the Wiki page:<br />
> **[Wiki - WebhookPayloadClient](https://github.com/kashew/calendly-v2-sdk/wiki/WebhookPayloadClient)**

***Parameters***
* **webhookSigningKey (string)** - Webhook Signing Key used to validate a webhook signature
* **tolerance (number)** - Number of seconds that will be tolerated since the creation of the webhook payload

***Example Usage***
```typescript
const webhookSigningKey = 'my_webhook_signing_key'
const tolerance = 180 // (i.e. 3 minutes)

const client = new WebhookPayloadClient(webhookSigningKey, tolerance)
```

### Method Signatures
`async verify(webhookSignature: String, message: WebhookPayloadEntity): Promise<void>`
> Calendly's v2 API Documentation:
> **[Verify Webhook Signatures](https://calendly.stoplight.io/docs/api-docs/docs/D-API-Webhook-Signatures.md)**

```typescript
/**
  * Creates a new Webhook Subscription
  */
async verify(webhookSignature: String, message: WebhookPayloadEntity): Promise<void>

type WebhookPayload = {
  event: WebhookSubscriptionEvent
  createdAt: Date
  payload: Invitee
}

type WebhookPayloadEntity = {
  event: string
  created_at: string
  payload: InviteeEntity
}

enum WebhookSubscriptionEvent {
  InviteeCreated = 'invitee.created',
  InviteeCanceled = 'invitee.canceled'
}

type InviteeEntity = {
  uri: string
  email: string
  name: string
  status: string
  questions_and_answers: QuestionAndAnswer[]
  timezone: string
  event: string
  created_at: string
  updated_at: string
  tracking: {
    utm_campaign: string
    utm_source: string
    utm_medium: string
    utm_content: string
    utm_term: string
    salesforce_uuid: string
  }
  text_reminder_number: string
  rescheduled: boolean
  old_invitee: string
  new_invitee: string
  cancel_url: string
  reschedule_url: string
}

type QuestionAndAnswer = {
  question: string
  answer: string
  position: number
}
```