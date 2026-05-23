# Google Sheets Credentials Troubleshooting

## Common Issues and Solutions

### 1. Firebase Admin SDK Credentials Mistaken for Google Service Account

**Symptom**: 
- Using a Firebase Admin SDK JSON file (like `gen-lang-client-*.json`) instead of a Google Cloud service account key
- Error: `Access denied. No credentials provided` or `The caller does not have permission (403)`
- The credential email will look like `firebase-adminsdk-*@project-id.iam.gserviceaccount.com`

**Solution**:
1. Go to Google Cloud Console (console.cloud.google.com)
2. Select your project (or create one)
3. Navigate to IAM & Admin > Service Accounts
4. Create a service account (e.g., `threads-sentiment-monitor@your-project.iam.gserviceaccount.com`)
5. Grant it the role: `Editor` on the specific Google Sheet (or at least `Service Account Token Creator`)
6. Go to Keys tab > Add Key > Create new key (JSON)
7. Download the JSON key file and use that as `GOOGLE_SHEETS_CREDENTIALS`
8. Share your Google Sheet with the service account email as **Editor**

### 2. Missing Google Sheets API Enable

**Symptom**:
- Service account has proper permissions but API calls fail with "API not enabled" or similar

**Solution**:
1. In Google Cloud Console, go to APIs & Services > Library
2. Search for "Google Sheets API"
3. Click Enable

### 3. Wrong Scope in Credentials

**Symptom**:
- Credentials valid but API rejects requests due to insufficient scope

**Solution**:
Ensure the service account has been granted appropriate scopes. For Google Sheets:
- `https://www.googleapis.com/auth/spreadsheets` (full access)
- Or more restrictive scopes if needed

When using gws CLI, it typically handles scopes automatically if using proper service account.

### 4. Permission Not Propagated

**Symptom**:
- Added service account as Editor but still getting 403 errors

**Solution**:
- Wait a few minutes for permission propagation
- Verify the exact email address matches
- Try removing and re-adding the permission
- Check if the spreadsheet ID is correct (from the URL: `https://docs.google.com/spreadsheets/d/[SPREADSHEET_ID]/edit`)

### 5. Using OAuth User Credentials Instead of Service Account

**Symptom**:
- Credentials work when you run manually but fail in cron job/background

**Solution**:
For automated/cron jobs, use service account credentials, not OAuth user credentials.
Service accounts don't require user interaction and are designed for server-to-server authentication.

## Verification Steps

1. Verify you have a Google Cloud service account JSON (not Firebase)
2. Check the JSON contains: `"type": "service_account"`
3. Confirm the email ends with `@your-project.iam.gserviceaccount.com`
4. Ensure the Google Sheet is shared with that email as Editor
5. Confirm Google Sheets API is enabled in the project
6. Test with: `gws sheets spreadsheets get --params '{"spreadsheetId": "YOUR_ID"}'` (with proper creds env var)

## References

- Google Sheets API overview: https://developers.google.com/sheets/api
- Service accounts guide: https://cloud.google.com/iam/docs/service-accounts
- gws CLI authentication: https://github.com/googleworkspace/cli#authentication