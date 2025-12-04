---
description: Start the debug log server to collect logs from your application
---

# Start Debug Log Server

Start the debug log server to collect logs programmatically from your application.

## Instructions

Run in a separate terminal:

```bash
node ~/.claude/plugins/debug-mode/skills/debug-mode/scripts/log-server.js
```

Or if installed elsewhere, find and run `log-server.js` from this plugin.

## How to Send Logs

Add this to your JavaScript/TypeScript code:

```javascript
// Quick one-liner
const dlog = (msg, data) => fetch('http://localhost:3333/log', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({level: 'debug', message: msg, data, source: 'app'})
});

// Usage
dlog('checkpoint reached', {value: myVar});
dlog('API response', {status: res.status, body: data});
```

For Python:

```python
import requests
dlog = lambda msg, data=None: requests.post('http://localhost:3333/log',
    json={'level': 'debug', 'message': msg, 'data': data}, timeout=1)

# Usage
dlog('checkpoint', {'value': my_var})
```

## How to Read Logs

```bash
# Get all logs as JSON
node ~/.claude/plugins/debug-mode/skills/debug-mode/scripts/read-logs.js --json

# Get only errors
node ~/.claude/plugins/debug-mode/skills/debug-mode/scripts/read-logs.js --errors

# Watch for new logs in real-time
node ~/.claude/plugins/debug-mode/skills/debug-mode/scripts/read-logs.js --watch

# Clear all logs
node ~/.claude/plugins/debug-mode/skills/debug-mode/scripts/read-logs.js --clear
```

## Server Endpoints

- `POST /log` - Send a log entry `{level, message, data, source}`
- `GET /logs` - Retrieve logs (supports `?level=error&limit=50`)
- `GET /errors` - Get only error logs
- `DELETE /logs` - Clear all logs
- `GET /health` - Check server status
