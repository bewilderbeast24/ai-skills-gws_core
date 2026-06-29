# GWS Core Example Scripts

## 1. Drive: Upload a File
```bash
gws drive +upload --file "./report.pdf" --name "Q3 Report" --mimeType "application/pdf"
```

## 2. Drive: List Files
```bash
gws drive files list --params '{"q": "mimeType=''application/vnd.google-apps.document''", "pageSize": 10}' --format table
```

## 3. Sheets: Read Data
```bash
gws sheets +get-values --spreadsheetId "1ABC..." --range "Sheet1!A1:D10" --format table
```

## 4. Sheets: Write Data
```bash
gws sheets +update-values --spreadsheetId "1ABC..." --range "Sheet1!A1" --values '[["Name", "Age"], ["Alice", 30], ["Bob", 25]]'
```

## 5. Gmail: Send an Email
```bash
gws gmail +send --to "user@example.com" --subject "Hello" --body "This is a test email."
```

## 6. Gmail: Read Inbox
```bash
gws gmail users.messages list --params '{"userId": "me", "q": "is:unread in:inbox", "maxResults": 5}' --format table
```

## 7. Calendar: Get Today's Agenda
```bash
gws calendar +agenda --calendarId "primary"
```

## 8. Calendar: Create an Event
```bash
gws calendar events insert \
  --params '{"calendarId": "primary"}' \
  --json '{
    "summary": "Team Sync",
    "start": {"dateTime": "2026-06-25T10:00:00Z"},
    "end": {"dateTime": "2026-06-25T11:00:00Z"}
  }'
```
