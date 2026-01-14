# Telegram Order Alerts

Receive instant Telegram notifications for new orders with smart high-value order highlighting.

## What It Does

```
E-commerce Platform → Webhook → Parse → High Value? → Telegram Alert
```

1. Receives order data via webhook
2. Parses order information (customer, total, items)
3. Checks if order exceeds €100 threshold
4. Sends appropriate notification (urgent for high-value, standard for others)
5. Responds with confirmation

## Prerequisites

- **n8n** 1.0+ (self-hosted or cloud)
- **Telegram** bot
- **E-commerce platform** with webhook support (WooCommerce, Shopify, etc.)

## Setup

### 1. Import the Workflow

Download `telegram-order-alerts.json` and import it into n8n.

### 2. Create Telegram Bot

1. Open Telegram and find [@BotFather](https://t.me/botfather)
2. Send `/newbot` and follow prompts
3. Copy the API token
4. Create a group or use direct messages
5. Get your Chat ID (send a message, then check `https://api.telegram.org/bot<TOKEN>/getUpdates`)

### 3. Configure n8n Credentials

1. In n8n, go to Credentials
2. Create new Telegram credentials
3. Paste your bot token

### 4. Set Environment Variables

```
TELEGRAM_CHAT_ID=your-chat-id
```

### 5. Connect Your E-commerce Platform

#### WooCommerce

1. Go to WooCommerce → Settings → Advanced → Webhooks
2. Add webhook:
   - Status: Active
   - Topic: Order created
   - Delivery URL: Your n8n webhook URL
   - Secret: (optional)

#### Shopify

1. Go to Settings → Notifications → Webhooks
2. Create webhook:
   - Event: Order creation
   - URL: Your n8n webhook URL

#### Custom Integration

Send a POST request with order data:

```javascript
fetch('YOUR_WEBHOOK_URL', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    id: 'ORD-12345',
    customer_name: 'John Doe',
    customer_email: 'john@example.com',
    total: '150.00',
    currency: 'EUR',
    items_count: 3,
    payment_method: 'Credit Card',
    status: 'processing'
  })
});
```

## Customization

### Change High-Value Threshold

Edit the "High Value Order?" node:
- Find the condition `parseFloat($json.total) >= 100`
- Change `100` to your desired threshold

### Add More Order Details

Edit the "Parse Order Data" node to extract additional fields:

```javascript
"shipping_address": "{{ $json.body.shipping?.address_1 || '' }}",
"products": {{ JSON.stringify($json.body.line_items?.map(i => i.name) || []) }},
```

### Different Alerts for Different Products

Add a Switch node after parsing to route based on product category:

```
Order → Parse → Switch (by category) → Different alerts
                  ├── Electronics → Alert Channel A
                  ├── Clothing → Alert Channel B
                  └── Other → General Alert
```

### Add Sound/Priority to Telegram

For urgent orders, edit the Telegram node:

```
"disable_notification": false
```

You can also use inline keyboard for quick actions:

```javascript
"reply_markup": {
  "inline_keyboard": [[
    {"text": "View Order", "url": "https://yourstore.com/admin/orders/{{ $json.order_id }}"},
    {"text": "Contact Customer", "url": "https://wa.me/{{ $json.customer_phone }}"}
  ]]
}
```

## Expected Payload

The workflow handles both WooCommerce-style and simplified payloads:

**WooCommerce style:**
```json
{
  "id": 12345,
  "status": "processing",
  "total": "150.00",
  "currency": "EUR",
  "billing": {
    "first_name": "John",
    "last_name": "Doe",
    "email": "john@example.com"
  },
  "line_items": [...],
  "payment_method_title": "Credit Card"
}
```

**Simplified:**
```json
{
  "order_id": "ORD-12345",
  "customer_name": "John Doe",
  "customer_email": "john@example.com",
  "total": "150.00",
  "currency": "EUR",
  "items_count": 3
}
```

## Notification Examples

**High Value Order (€100+):**
```
🔥 HIGH VALUE ORDER! 🔥

🛒 Order #ORD-12345

👤 Customer: John Doe
📧 john@example.com

💰 Total: EUR 150.00
📦 Items: 3
💳 Payment: Credit Card

✅ Status: processing

⏰ 15/01/2025 14:30
```

**Standard Order:**
```
🛒 New Order #ORD-12346

👤 Jane Smith
💰 EUR 45.00
📦 2 item(s)

⏰ 14:35
```

## Troubleshooting

### Not receiving notifications

1. Test the bot: send `/start` to your bot
2. Verify Chat ID is correct
3. Check if webhook is active in n8n
4. Test webhook manually with curl

### Wrong order data

Different platforms send data in different formats. Check the "Parse Order Data" node and adjust field mappings.

### Duplicate notifications

E-commerce platforms may send multiple webhooks for the same order (created, updated). Add deduplication:

```javascript
// In a Code node, check if already processed
const orderId = $json.order_id;
const processed = await $workflow.staticData.get(orderId);
if (processed) {
  return []; // Skip
}
await $workflow.staticData.set(orderId, true);
return items;
```
