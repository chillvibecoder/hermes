# Google Sheets Setup Troubleshooting

## Common Issues and Solutions

### 403 Permission Errors
When you encounter "The caller does not have permission" (403 error):

1. **Share the Google Sheet with the service account**:
   - Open your Google Sheet
   - Click "Share" button
   - Add the service account email (found in the JSON key file under "client_email")
   - Set permission to "Editor"
   - Click "Send"

2. **Enable Google Sheets API**:
   - Go to Google Cloud Console
   - Select your project
   - Navigate to APIs & Services > Library
   - Search for "Google Sheets API"
   - Click "Enable"

3. **Verify OAuth Scopes**:
   - Ensure the service account has the `https://www.googleapis.com/auth/spreadsheets` scope
   - For gws CLI, this is typically handled automatically when using service account authentication

### Authentication Issues
If you get "No credentials provided":

1. **Set the correct environment variable**:
   ```bash
   export GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE="/path/to/your/service-account-key.json"
   ```

2. **Verify the JSON key file is valid**:
   - Should contain: type, project_id, private_key_id, private_key, client_email, client_id, etc.
   - The file should be readable by the user running the command

### Using gws CLI with Service Accounts
The gws CLI supports service account authentication via:

1. **Environment Variable**:
   ```bash
   export GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE="/path/to/service-account.json"
   ```

2. **Default Locations** (checked in order):
   - `~/.config/gws/credentials.json`
   - `~/gws_credentials.json`
   - `./gws_credentials.json`

### Testing Your Setup
After configuring credentials, test with:
```bash
gws sheets +read --spreadsheet YOUR_SHEET_ID --range "A1:B1"
```

If successful, you should see the values from cells A1 and B1.

### Cron Job Specific Notes
When running via Hermes cron jobs:
- Environment variables must be set using the `--env` flag when creating/editing the cron job
- The credentials file path should be absolute or relative to the job's workdir
- The service account must have access to the sheet BEFORE the cron job runs

## Troubleshooting Flow
1. Verify credentials file exists and is valid JSON
2. Check that GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE is set correctly
3. Confirm service account email is added as Editor to the Google Sheet
4. Ensure Google Sheets API is enabled in Google Cloud Console
5. Test with a simple read operation before attempting append