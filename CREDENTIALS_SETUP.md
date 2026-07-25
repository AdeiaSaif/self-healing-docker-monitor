# Credentials Setup Guide

This document explains how to configure all required credentials for the Self-Healing Docker Monitor workflow.

## Required Credentials

### 1. Portainer API Key

**Where to find:**
- Log in to your Portainer dashboard
- Click on your username → Account Settings
- Navigate to the "API tokens" section
- Click "Create API token"

**What to copy:**
- The full API token value

**Where to paste in workflow:**
- Replace `YOUR_PORTAINER_API_KEY` in all three HTTP Request nodes:
  - HTTP Request (initial container check)
  - HTTP Request1 (restart container)
  - HTTP Request2 (fetch logs)

---

### 2. Mistral Cloud API Key

**Where to find:**
- Go to [Mistral Console](https://console.mistral.ai/)
- Sign in or create an account
- Navigate to API keys section
- Create a new API key

**What to copy:**
- The API key value

**Where to add in N8N:**
1. In N8N, go to Credentials
2. Click "Create New" → Select "Mistral Cloud"
3. Paste your API key
4. Save and note the credential ID
5. Update the "Mistral Cloud Chat Model" node with this credential ID

---

### 3. Discord Webhook

**Where to find:**
1. Open your Discord server
2. Go to the channel where you want notifications
3. Channel Settings → Integrations → Webhooks
4. Click "Create Webhook"
5. Copy the webhook URL

**What to extract:**
- From URL: `https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN`
- Extract the `YOUR_WEBHOOK_ID` part

**Where to add in N8N:**
1. In N8N, go to Credentials
2. Click "Create New" → Select "Discord Webhook"
3. Paste your webhook URL
4. Save and note the credential ID
5. Update the Discord node with this credential ID

**In the workflow:**
- Replace `YOUR_DISCORD_WEBHOOK_ID` in the Discord node

---

### 4. N8N Instance ID

**Where to find:**
- This is unique to your N8N installation
- Can be found in:
  - Settings → General Information
  - Or in the database/configuration

**Where to update:**
- Replace `YOUR_INSTANCE_ID` in the workflow meta section

---

## Verification Steps

After setting up all credentials:

1. ✅ Verify Portainer connectivity:
   - Test the "HTTP Request" node
   - Should return list of containers

2. ✅ Verify Mistral API:
   - Test the "Mistral Cloud Chat Model" node
   - Should connect without authentication errors

3. ✅ Verify Discord webhook:
   - Test the "Discord" node
   - Should send a test message to your channel

4. ✅ Run a test workflow execution:
   - Manually trigger the workflow
   - Should complete without errors

---

## Security Best Practices

- **Never** commit credentials to git
- Use N8N's built-in credential management
- Rotate API keys regularly
- Use environment-specific webhook URLs
- Consider using separate Discord channels for dev/prod alerts
- Enable API key expiration where possible

---

## Troubleshooting

**Connection refused to Portainer:**
- Verify the Portainer URL: `http://172.17.0.1:9000/`
- Check if Portainer is running and accessible
- Confirm API key has correct permissions

**Mistral API errors:**
- Verify API key is not expired
- Check Mistral account has available credits
- Ensure you're using the correct API endpoint

**Discord webhook not working:**
- Verify webhook URL is correct and not expired
- Check bot permissions in Discord channel
- Confirm message format is valid JSON

