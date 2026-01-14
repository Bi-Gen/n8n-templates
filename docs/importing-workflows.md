# How to Import Workflows

This guide explains how to import workflow templates into your n8n instance.

## Method 1: Import via UI (Recommended)

### Step 1: Download the workflow file

Download the `.json` file from this repository. You can either:

- Clone the entire repository:
  ```bash
  git clone https://github.com/Bi-Gen/n8n-templates.git
  ```

- Download a single file directly from GitHub by clicking on the workflow and then clicking "Download raw file"

### Step 2: Open n8n

Navigate to your n8n instance:
- **Self-hosted**: Usually `http://localhost:5678`
- **n8n Cloud**: `https://app.n8n.cloud`

### Step 3: Import the workflow

1. Click the **+** button or **Add Workflow**
2. Select **Import from File**
3. Choose your downloaded `.json` file
4. The workflow will appear in your editor

### Step 4: Configure credentials

Most workflows require credentials (API keys, tokens, etc.). You'll see red warning icons on nodes that need configuration:

1. Double-click on a node with a warning
2. In the **Credentials** section, click **Create New**
3. Enter your API key or authenticate with OAuth
4. Save and close

### Step 5: Test and activate

1. Click **Execute Workflow** to run a manual test
2. Verify the output is correct
3. Toggle the **Active** switch to enable automatic execution

## Method 2: Import via API

For automation or bulk imports, use the n8n API:

```bash
curl -X POST \
  http://localhost:5678/api/v1/workflows \
  -H "Content-Type: application/json" \
  -H "X-N8N-API-KEY: your-api-key" \
  -d @workflow-file.json
```

## Method 3: Copy-Paste Nodes

If you only need part of a workflow:

1. Open the `.json` file in a text editor
2. Copy the entire content
3. In n8n, press `Ctrl+V` (or `Cmd+V` on Mac)
4. The nodes will be pasted into your current workflow

## Troubleshooting

### "Credentials not found" error

This means the workflow references credentials that don't exist in your instance. Solution:
1. Create the required credentials first
2. Edit each node to use your new credentials

### "Unknown node type" error

The workflow uses a node that isn't installed. Solution:
1. Go to **Settings** → **Community Nodes**
2. Install the missing node package
3. Re-import the workflow

### Workflow imports but doesn't run

Check the trigger node:
- **Webhook triggers**: Copy the webhook URL and configure it in your external service
- **Schedule triggers**: Verify the cron expression matches your timezone
- **App triggers**: Ensure OAuth is properly connected

## Need Help?

- Check the specific workflow's documentation in the `/docs` folder
- Open an issue on [GitHub](https://github.com/Bi-Gen/n8n-templates/issues)
- Visit [n8n Community Forum](https://community.n8n.io)
