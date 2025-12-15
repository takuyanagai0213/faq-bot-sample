# Technical FAQ

## API Access

### How do I get an API key?

1. Go to **Settings > API**
2. Click "Generate New Key"
3. Name your key (e.g., "Production", "Development")
4. Copy the key immediately (it won't be shown again)

**Security note:** Never share your API key or commit it to version control.

### What is the API rate limit?

| Plan | Rate Limit |
|------|------------|
| Free | 100 requests/hour |
| Starter | 1,000 requests/hour |
| Business | 10,000 requests/hour |
| Enterprise | Custom (up to 100,000/hour) |

Rate limit headers are included in all API responses:
- `X-RateLimit-Limit`: Maximum requests allowed
- `X-RateLimit-Remaining`: Requests remaining
- `X-RateLimit-Reset`: Unix timestamp when limit resets

### API Documentation

Full API documentation is available at: https://docs.example.com/api

## Integrations

### What integrations are available?

Native integrations:
- Slack
- Microsoft Teams
- Google Workspace
- Salesforce
- Zapier (500+ apps)

### How do I set up Slack integration?

1. Go to **Settings > Integrations**
2. Find Slack and click "Connect"
3. Authorize the app in your Slack workspace
4. Select the channels for notifications
5. Configure notification preferences

## Troubleshooting

### I can't log in

1. **Check your email/password:** Ensure caps lock is off
2. **Clear browser cache:** Try incognito/private mode
3. **Check status page:** https://status.example.com
4. **Reset password:** Use "Forgot password?" link
5. **Contact support:** If issue persists

### Data is not syncing

1. Check your internet connection
2. Try refreshing the page (Ctrl/Cmd + R)
3. Clear browser cache and cookies
4. Check if any browser extensions are blocking requests
5. Verify API key hasn't expired (for API integrations)

### Dashboard is loading slowly

1. **Reduce date range:** Narrow the time period being displayed
2. **Check filters:** Remove unnecessary filters
3. **Browser:** Try a different browser
4. **Extensions:** Disable browser extensions temporarily
5. **Network:** Test your internet speed

If issues persist, contact support with:
- Browser name and version
- Screenshot of the issue
- Steps to reproduce
- Time when issue occurred

## Data & Security

### Where is my data stored?

Data is stored in secure cloud infrastructure:
- Primary: AWS Tokyo region (ap-northeast-1)
- Backup: AWS Osaka region (ap-northeast-3)

### How is my data encrypted?

- **In transit:** TLS 1.3
- **At rest:** AES-256 encryption
- **Database:** Encrypted with AWS KMS

### Do you have SOC 2 compliance?

Yes, we are SOC 2 Type II certified. Request our audit report at security@example.com.
