# Setting Up Credentials

This guide covers how to configure credentials for the most common services used in our templates.

## Overview

n8n credentials are securely stored configurations that allow workflows to authenticate with external services. Each service requires specific credentials.

## Common Credentials

### Telegram Bot

Used in: `telegram-order-alerts.json`, notification workflows

**Steps:**
1. Open Telegram and search for [@BotFather](https://t.me/botfather)
2. Send `/newbot` and follow the prompts
3. Copy the **API Token** (looks like `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)
4. In n8n, create a **Telegram** credential with this token

**Getting your Chat ID:**
1. Send a message to your bot
2. Visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
3. Find `"chat":{"id":123456789}` - that's your Chat ID

---

### Notion

Used in: `lead-capture-notion.json`, database workflows

**Steps:**
1. Go to [Notion Integrations](https://www.notion.so/my-integrations)
2. Click **New Integration**
3. Name it (e.g., "n8n Automation")
4. Copy the **Internal Integration Token**
5. In your Notion database, click **...** → **Add connections** → select your integration
6. In n8n, create a **Notion** credential with the token

---

### Google Services (Sheets, Drive, Gmail)

Used in: `daily-db-backup.json`, spreadsheet workflows

**Steps:**
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select existing
3. Enable the required APIs (Sheets API, Drive API, Gmail API)
4. Go to **Credentials** → **Create Credentials** → **OAuth Client ID**
5. Select **Desktop App**
6. Download the JSON file
7. In n8n, create a **Google** credential and complete OAuth flow

---

### SMTP (Email Sending)

Used in: `invoice-generator.json`, email workflows

**Common providers:**

| Provider | SMTP Host | Port | Security |
|----------|-----------|------|----------|
| Gmail | smtp.gmail.com | 587 | STARTTLS |
| Outlook | smtp.office365.com | 587 | STARTTLS |
| SendGrid | smtp.sendgrid.net | 587 | STARTTLS |

**Gmail App Password:**
1. Enable 2FA on your Google account
2. Go to [App Passwords](https://myaccount.google.com/apppasswords)
3. Generate a new app password for "Mail"
4. Use this password in n8n (not your regular password)

---

### PostgreSQL / MySQL

Used in: `daily-db-backup.json`, database workflows

**Required information:**
- **Host**: Your database server address
- **Port**: 5432 (PostgreSQL) or 3306 (MySQL)
- **Database**: Database name
- **User**: Database username
- **Password**: Database password

**Connection string format:**
```
postgresql://user:password@host:5432/database
mysql://user:password@host:3306/database
```

---

### Webhook (Generic)

Used in: Most trigger workflows

Webhooks don't require credentials in n8n. Instead:
1. Create a Webhook trigger node
2. Copy the generated URL
3. Configure the external service to send data to this URL

**Security tip:** Use the "Header Auth" option to validate incoming requests.

---

### Slack

Used in: Notification workflows

**Steps:**
1. Go to [Slack API Apps](https://api.slack.com/apps)
2. Click **Create New App** → **From scratch**
3. Add required scopes under **OAuth & Permissions**:
   - `chat:write`
   - `channels:read`
4. Install to workspace
5. Copy the **Bot User OAuth Token**
6. In n8n, create a **Slack** credential with this token

---

## Security Best Practices

1. **Never commit credentials** to version control
2. **Use environment variables** for sensitive data in self-hosted n8n
3. **Rotate tokens** periodically
4. **Use OAuth** when available instead of API keys
5. **Limit scopes** to only what's needed

## Environment Variables (Self-Hosted)

For self-hosted n8n, you can use environment variables:

```bash
# In your .env or docker-compose.yml
N8N_ENCRYPTION_KEY=your-encryption-key
DB_POSTGRESDB_PASSWORD=your-db-password
```

Then reference in credentials:
```
{{$env.DB_POSTGRESDB_PASSWORD}}
```

## Troubleshooting

### "Invalid credentials" error

- Double-check the API key/token is correct
- Verify the service is properly connected (for OAuth)
- Check if the token has expired

### "Permission denied" error

- Ensure the credentials have the required scopes
- For Notion: verify the integration is added to the database
- For Google: check that the required API is enabled

### "Connection refused" error

- Verify the host/port is correct
- Check firewall rules
- For databases: ensure remote connections are allowed

## Need Help?

Each workflow's documentation includes specific credential requirements. Check the `/docs` folder for detailed guides.
