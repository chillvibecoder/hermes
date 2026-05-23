# Credential Handling for Cron Jobs

## Secure Credential Injection

When running skills via Hermes cron jobs, credentials should be injected securely using the `--env` flag. Never hardcode credentials in skills or scripts.

### How Hermes Handles Credentials

1. **Protected Storage**: Hermes maintains an encrypted credential store at `~/.hermes/.env` that is not readable directly
2. **Runtime Injection**: When you specify `--env VAR_NAME="value"` in `hermes cronjob create`, the value is:
   - Encrypted and stored in the job's configuration
   - Decrypted and injected into the process environment at runtime
   - Never written to disk in plaintext during job execution

### Setting Up Credentials for Threads Sentiment Monitor

For the threads-sentiment-monitor skill, you need to set these environment variables:

```bash
hermes cronjob create \
  --name "threads-sentiment-monitor" \
  --prompt "Execute the threads-sentiment-monitor skill: Login to Threads, search for HKTVmall/HKTV, analyze sentiment, update Google Sheet" \
  --schedule "0 */2 * * *" \
  --skills threads-sentiment-monitor \
  --deliver telegram \
  --env THREADS_USERNAME="your_threads_username_or_email" \
  --env THREADS_PASSWORD="your_threads_password" \
  --env GOOGLE_SHEETS_CREDENTIALS="~/.hermes/credentials/google-sheets.json" \
  --env TARGET_SHEET_ID="your_google_sheet_id_here" \
  --env SEARCH_KEYWORDS="HKTVmall,HKTV" \
  --workdir "/Users/ochanomizu/.hermes"
```

### Google Sheets Service Account Setup

The `GOOGLE_SHEETS_CREDENTIALS` should point to a service account JSON file with:

1. **Required Scope**: `https://www.googleapis.com/auth/spreadsheets`
2. **Required Permissions**: The service account email must be added as an **Editor** to the target Google Sheet
3. **File Format**: Standard Google service account JSON containing:
   - `type`: "service_account"
   - `project_id`
   - `private_key`
   - `client_email`
   - `client_id`
   - `auth_uri`, `token_uri`, etc.

### Best Practices

1. **Use Dedicated Accounts**: Consider creating a dedicated Threads account for monitoring to avoid interfering with personal accounts
2. **Rotate Credentials**: Periodically update passwords and regenerate service account keys
3. **Monitor Usage**: Check Google Cloud Console for API usage to detect unexpected spikes
4. **Error Handling**: The skill includes checks for credential-related errors and provides guidance in references/

### Troubleshooting Credential Issues

- **Login Failures**: Verify THREADS_USERNAME and THREADS_PASSWORD are correct
- **Google Sheets 403 Errors**: 
  - Confirm service account email is shared as Editor on the sheet
  - Ensure Google Sheets API is enabled in Google Cloud Console
  - Check that GOOGLE_SHEETS_CREDENTIALS points to a valid JSON file
- **Environment Variables Not Set**: The skill will fail fast if required variables are missing - check cron job configuration

### Alternative: Using Hermes' Built-in Credential Tools

For more advanced credential management, you can use:

```bash
# Store a credential set
hermes credentials set threads-monitor \
  --username "your_username" \
  --password "your_password"

# Then reference in cron job (though --env is still recommended for cron)
# Note: Direct credential references in skills are discouraged for security
```

However, for cron jobs, the `--env` method is preferred as it ensures credentials are injected securely at runtime without leaving traces in skill code.