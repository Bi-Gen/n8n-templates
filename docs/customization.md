# Customization Best Practices

This guide explains how to adapt workflow templates to your specific needs while maintaining reliability.

## General Principles

### 1. Understand Before Modifying

Before making changes:
1. Read the workflow's documentation
2. Run the workflow once to understand the data flow
3. Check the output of each node using **Execute Workflow**

### 2. Make Incremental Changes

Don't modify everything at once:
1. Change one node at a time
2. Test after each change
3. Use version history to rollback if needed

### 3. Keep the Original

Before heavy customization:
1. Duplicate the workflow
2. Keep the original as reference
3. Name your version clearly (e.g., "Lead Capture - Custom v2")

---

## Common Customizations

### Changing the Trigger

**From Webhook to Schedule:**
```
Original: Webhook (receives data externally)
Modified: Schedule Trigger (runs at specific times)
```

You'll need to add a node to fetch data (HTTP Request, Database query, etc.)

**From Schedule to Webhook:**
```
Original: Schedule (runs periodically)
Modified: Webhook (triggered by external event)
```

Data will come from the webhook payload instead of being fetched.

---

### Modifying Data Transformation

Most workflows include a **Set** or **Code** node for data transformation.

**Example - Adding a field:**
```javascript
// Original
return {
  name: $input.item.json.name,
  email: $input.item.json.email
};

// Modified - adding phone field
return {
  name: $input.item.json.name,
  email: $input.item.json.email,
  phone: $input.item.json.phone || 'N/A'
};
```

**Example - Formatting dates:**
```javascript
// Convert timestamp to readable date
const date = new Date($input.item.json.timestamp);
return {
  ...items[0].json,
  formatted_date: date.toLocaleDateString('it-IT')
};
```

---

### Adding Conditional Logic

Use the **IF** node to create branches:

```
           ┌─→ [High Value Path] → Premium notification
[IF Node] ─┤
           └─→ [Low Value Path] → Standard notification
```

**Example conditions:**
- `{{ $json.total }} > 1000` → High value order
- `{{ $json.email }}.includes('@company.com')` → Internal user
- `{{ $json.status }} === 'urgent'` → Priority handling

---

### Changing Destinations

**Notion → Google Sheets:**
1. Remove the Notion node
2. Add Google Sheets node
3. Map the same fields to spreadsheet columns

**Telegram → Slack:**
1. Remove the Telegram node
2. Add Slack node
3. Adjust message formatting (Slack uses different markdown)

**Email → Webhook:**
1. Remove the Email node
2. Add HTTP Request node
3. Configure POST request with JSON body

---

### Adding Error Handling

Wrap critical nodes with error handling:

```
[Main Node] → [Success Path]
     ↓
[Error Trigger] → [Error Notification]
```

**Using the Error Trigger node:**
1. Add an **Error Trigger** node
2. Connect it to a notification (Telegram, Email, Slack)
3. The workflow will alert you when errors occur

**Using Try/Catch in Code nodes:**
```javascript
try {
  // Your logic here
  const result = riskyOperation();
  return { success: true, data: result };
} catch (error) {
  return { success: false, error: error.message };
}
```

---

### Adding Logging

For debugging and monitoring, add logging nodes:

```javascript
// In a Code node
console.log('Processing item:', $input.item.json);

// Or send to external logging
// Add HTTP Request node to send to your logging service
```

---

## Advanced Customizations

### Looping Over Items

Use the **Split In Batches** node to process items one at a time:

```
[Get Items] → [Split In Batches] → [Process Each] → [Merge Results]
```

Useful for:
- API rate limits
- Sequential processing requirements
- Progress tracking

### Merging Data Sources

Use the **Merge** node to combine data:

```
[Source A] ─┐
            ├→ [Merge] → [Combined Data]
[Source B] ─┘
```

Merge modes:
- **Append**: Combine all items
- **Merge by Index**: Match items by position
- **Merge by Key**: Match items by field value

### Sub-Workflows

For complex logic, create sub-workflows:

1. Create a separate workflow for reusable logic
2. Use the **Execute Workflow** node to call it
3. Pass data as input, receive results as output

Benefits:
- Cleaner main workflow
- Reusable components
- Easier testing

---

## Performance Tips

1. **Limit data early**: Filter unnecessary items at the start
2. **Batch API calls**: Use batch endpoints when available
3. **Cache when possible**: Store frequently-used data
4. **Use webhooks over polling**: More efficient for real-time needs
5. **Set appropriate intervals**: Don't poll more often than needed

---

## Testing Customizations

### Manual Testing

1. Click **Execute Workflow**
2. Check each node's output
3. Verify the final result

### Using Test Data

1. Add a **Set** node at the start
2. Define test data manually
3. Bypass the trigger during testing
4. Remove or disable before production

### Monitoring in Production

1. Enable **Execution History** in settings
2. Check for failed executions regularly
3. Set up error notifications

---

## Need Help?

- Check the original workflow's documentation
- Open an issue on [GitHub](https://github.com/Bi-Gen/n8n-templates/issues)
- Join the [n8n Community](https://community.n8n.io)
