# Lead Capture to Notion

Automatically capture form submissions and organize leads in Notion with instant Telegram notifications.

## What It Does

```
Website Form → Webhook → Notion Database + Telegram Alert
```

1. Receives form data via webhook
2. Transforms and validates the data
3. Creates a new page in your Notion CRM database
4. Sends you a Telegram notification
5. Responds to the webhook with success confirmation

## Prerequisites

- **n8n** 1.0+ (self-hosted or cloud)
- **Notion** account with a database for leads
- **Telegram** bot (optional, for notifications)

## Setup

### 1. Import the Workflow

Download `lead-capture-notion.json` and import it into n8n.

### 2. Create Notion Database

Create a Notion database with these properties:

| Property | Type | Required |
|----------|------|----------|
| Name | Title | Yes |
| Email | Email | Yes |
| Phone | Phone | No |
| Source | Select | No |
| Status | Select | No |
| Created | Date | No |

**Select options for Source:** Website, Referral, Social, Ad, Other
**Select options for Status:** New, Contacted, Qualified, Lost

### 3. Configure Notion Integration

1. Go to [Notion Integrations](https://www.notion.so/my-integrations)
2. Create a new integration
3. Copy the Internal Integration Token
4. Add the integration to your database (Share → Invite → Select integration)
5. In n8n, create Notion credentials with the token

### 4. Set Environment Variables

Configure these environment variables in n8n:

```
NOTION_DATABASE_ID=your-database-id
TELEGRAM_CHAT_ID=your-chat-id (optional)
```

To find your Notion Database ID:
- Open the database in Notion
- Copy the URL: `notion.so/workspace/DATABASE_ID?v=...`
- The DATABASE_ID is the 32-character string

### 5. Configure Your Form

Point your form to the webhook URL. Example HTML:

```html
<form action="YOUR_WEBHOOK_URL" method="POST">
  <input type="text" name="name" required>
  <input type="email" name="email" required>
  <input type="tel" name="phone">
  <input type="hidden" name="source" value="Website">
  <textarea name="message"></textarea>
  <button type="submit">Submit</button>
</form>
```

Or send JSON via JavaScript:

```javascript
fetch('YOUR_WEBHOOK_URL', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'John Doe',
    email: 'john@example.com',
    phone: '+1234567890',
    source: 'Website',
    message: 'Interested in your services'
  })
});
```

## Customization

### Add More Fields

Edit the "Transform Lead Data" node to add fields:

```javascript
"Company": "{{ $json.body.company || '' }}",
"Budget": "{{ $json.body.budget || 'Not specified' }}",
```

Then add corresponding properties to your Notion database.

### Change Notification Channel

Replace the Telegram node with:
- **Slack**: Use Slack node with webhook or bot token
- **Email**: Use Email Send node
- **Discord**: Use Discord node with webhook

### Add Lead Scoring

Add a Code node after transformation:

```javascript
let score = 0;
if ($json.phone) score += 20;
if ($json.message?.length > 50) score += 15;
if ($json.source === 'Referral') score += 30;

return [{ json: { ...$json, lead_score: score } }];
```

## Webhook Payload

The webhook accepts this structure:

```json
{
  "name": "string (required)",
  "email": "string (required)",
  "phone": "string (optional)",
  "source": "string (optional, default: 'Website')",
  "message": "string (optional)"
}
```

Data can be sent as:
- JSON body (`Content-Type: application/json`)
- Form data (`Content-Type: application/x-www-form-urlencoded`)

## Response

Success response:
```json
{
  "success": true,
  "message": "Lead received successfully"
}
```

## Troubleshooting

### "Credentials not found"

Create Notion credentials in n8n and update the node to use them.

### "Database not found"

- Verify the database ID is correct
- Ensure the integration is added to the database in Notion

### Webhook not receiving data

- Check if the webhook is active (toggle in n8n)
- Verify the URL is correct
- Test with curl: `curl -X POST -H "Content-Type: application/json" -d '{"name":"Test","email":"test@test.com"}' YOUR_WEBHOOK_URL`

### Missing fields in Notion

Ensure your Notion database has properties matching the expected names and types.
