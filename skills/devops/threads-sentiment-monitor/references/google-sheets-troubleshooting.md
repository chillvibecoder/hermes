# Google Sheets API Troubleshooting Guide

## Common 403 Permission Errors

When the Threads sentiment monitor encounters a 403 error from Google Sheets API, it typically means:

### 1. Service Account Not Shared on Sheet
**Symptom:** API returns 403 Permission denied when trying to write to sheet
**Fix:** 
- Open your Google Sheet
- Click "Share" button
- Add the service account email (found in your JSON credentials file) as an **Editor**
- **Important:** Must be Editor, not Viewer or Commenter

### 2. Google Sheets API Not Enabled
**Symptom:** API returns 403 with message about API not enabled
**Fix:**
- Go to Google Cloud Console (console.cloud.google.com)
- Select your project
- Navigate to APIs & Services > Library
- Search for "Google Sheets API"
- Click Enable

### 3. Insufficient OAuth Scopes
**Symptom:** 403 when trying to access spreadsheets
**Fix:** Ensure credentials have proper scopes:
- Required scope: `https://www.googleapis.com/auth/spreadsheets`
- When creating service account, ensure it has this scope enabled

### 4. Wrong Spreadsheet ID
**Symptom:** 404 or 403 when accessing non-existent sheet
**Fix:**
- Verify the TARGET_SHEET_ID environment variable matches your sheet's ID
- Sheet ID is the long string in the URL: `https://docs.google.com/spreadsheets/d/[SHEET_ID]/edit`

## Verification Steps

To test if your service account has access:

1. Share the sheet with the service account email as Editor
2. Wait 1-2 minutes for permissions to propagate
3. Use the gws CLI to test:
   ```bash
   gws sheets read --sheet-id YOUR_SHEET_ID --range "A1:D1"
   ```
4. If successful, you should see your header row

## Prevention for Cron Jobs

When setting up the cron job, ensure:
- GOOGLE_SHEETS_CREDENTIALS points to valid service account JSON
- TARGET_SHEET_ID is correct
- The sheet has been shared with the service account email
- Consider adding a verification step in your skill that tests sheet access before attempting writes

## Credential File Location

Recommended location: `~/.hermes/credentials/google-sheets.json`
Ensure this file is:
- Readable by the Hermes process
- Contains valid service account JSON with:
  - type: "service_account"
  - project_id, private_key, client_email fields
  - Proper scopes enabled