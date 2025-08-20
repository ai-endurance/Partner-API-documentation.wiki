# Webhooks and Events

AI Endurance sends webhook notifications to your configured endpoint when specific events occur. This enables real-time integration and responsive user experiences.

## Configuration

Webhooks are sent to your configured `<event_url>` with authentication via the `X-Api-Key` header:

```http
POST https://your-domain.com/webhook-endpoint
Headers:
  X-Api-Key: your_event_url_key
  Content-Type: application/json
```

## Event Types

### Plan Finding Complete

Sent when training plan generation is finished.

```json
{
  "eventType": "find_plan_complete",
  "userId": "user_123",
  "eventId": "evt_abc123"
}
```

**When triggered:**
- After `do_find_plan` task completes
- When automatic plan generation finishes

**Next steps:**
- Fetch plan details from `/training_plan_partner/?user=123`
- Retrieve workouts from `/future_workout_static_partner/?plan=456`

### Bulk FIT Import Complete

Sent when bulk activity import finishes processing.

```json
{
  "eventType": "bulk_fit_import_complete",
  "userId": "user_123",
  "eventId": "evt_def456"
}
```

**When triggered:**
- After processing all FIT files with priority=0
- Following `bulk_fit_transfer_complete` task

**Next steps:**
- Fetch updated activity history
- Request training plan if `is_initial_import=true`

### Individual FIT File Import Complete

Sent when a single activity file is processed.

```json
{
  "eventType": "fit_import_complete",
  "userId": "user_123",
  "summaryId": "garmin_summary_789",
  "actType": "Run",
  "actId": "activity_456",
  "eventId": "evt_ghi789"
}
```

**Fields:**
- `summaryId`: Original identifier from FIT ping
- `actType`: "Ride", "Run", or "Swim"
- `actId`: Activity ID in the corresponding detail endpoint

**Next steps:**
- Fetch activity details based on `actType`:
  - Ride: `/cycling_activity_detail_partner/`
  - Run: `/running_activity_detail_partner/`
  - Swim: `/swimming_activity_detail_partner/`

### Model Training Complete

Sent when ML model retraining finishes.

```json
{
  "eventType": "train_model_complete",
  "userId": "user_123",
  "did_create_new_plan": false,
  "eventId": "evt_jkl012"
}
```

**Fields:**
- `did_create_new_plan`: `true` if training triggered automatic plan creation

**When triggered:**
- After `do_train_model` task completes
- When sufficient new data enables features (e.g., running power)

**Next steps:**
- If `did_create_new_plan=true`, fetch new plan details
- Update user zones if changed

### Corrupt FIT File

Sent when a FIT file cannot be processed.

```json
{
  "eventType": "fit_file_corrupt",
  "userId": "user_123",
  "summaryId": "garmin_summary_bad",
  "eventId": "evt_mno345"
}
```

**Next steps:**
- Log error for debugging
- Optionally notify user
- Request file re-upload if possible

### Notification Created

Sent when AI Endurance creates a user notification requiring action.

```json
{
  "eventType": "notification_created",
  "userId": "user_123",
  "notificationId": "notif_678",
  "eventId": "evt_pqr678"
}
```

**Next steps:**
- Fetch notification from `/notification_partner/?user=123`
- Present to user for confirmation
- Send response via `/task_partner/` with `do_adapt_plan`

See [User Notifications](User-Notifications) for detailed notification handling.

### Recovery Model Ready

Sent when recovery calculations are updated.

```json
{
  "eventType": "recovery_model_ready",
  "userId": "user_123",
  "recoveryModelId": "recovery_901",
  "eventId": "evt_stu901"
}
```

**When triggered:**
- After daily check-in data processing
- Following significant training load changes

**Next steps:**
- Fetch recovery scores from `/recovery_model_partner/?user=123`
- Update workout recommendations if needed

## Webhook Security

### Verification

Always verify webhooks using the `X-Api-Key` header:

```python
def handle_webhook(request):
    api_key = request.headers.get('X-Api-Key')
    if api_key != YOUR_EVENT_URL_KEY:
        return 401  # Unauthorized
    
    # Process webhook
    data = request.json
    ...
```

### Retry Policy

AI Endurance implements the following retry policy:

1. Initial attempt
2. Retry after 30 seconds if failed
3. Retry after 2 minutes if failed
4. Retry after 10 minutes if failed
5. Mark as failed and log

**Expected responses:**
- `200 OK`: Webhook processed successfully
- `4xx`: Client error, no retry
- `5xx`: Server error, will retry

## Implementation Example

### Node.js Express

```javascript
const express = require('express');
const app = express();

app.post('/webhook', express.json(), (req, res) => {
  // Verify authentication
  if (req.headers['x-api-key'] !== process.env.EVENT_URL_KEY) {
    return res.status(401).send('Unauthorized');
  }

  const { eventType, userId, eventId } = req.body;

  // Process based on event type
  switch(eventType) {
    case 'find_plan_complete':
      handlePlanComplete(userId);
      break;
    case 'fit_import_complete':
      handleActivityImport(req.body);
      break;
    case 'notification_created':
      handleNotification(userId, req.body.notificationId);
      break;
    // ... handle other events
  }

  // Always return 200 to acknowledge receipt
  res.status(200).send('OK');
});

async function handlePlanComplete(userId) {
  // Fetch and display new training plan
  const plan = await fetchTrainingPlan(userId);
  updateUserInterface(plan);
}
```

### Python Flask

```python
from flask import Flask, request, jsonify
import os

app = Flask(__name__)

@app.route('/webhook', methods=['POST'])
def handle_webhook():
    # Verify authentication
    if request.headers.get('X-Api-Key') != os.environ['EVENT_URL_KEY']:
        return '', 401
    
    data = request.json
    event_type = data.get('eventType')
    user_id = data.get('userId')
    
    # Process based on event type
    if event_type == 'find_plan_complete':
        handle_plan_complete(user_id)
    elif event_type == 'fit_import_complete':
        handle_activity_import(data)
    elif event_type == 'notification_created':
        handle_notification(user_id, data.get('notificationId'))
    
    return '', 200

def handle_plan_complete(user_id):
    # Implementation
    pass
```

## Testing Webhooks

### Using ngrok for Local Development

1. Install ngrok: `npm install -g ngrok`
2. Start local server: `node server.js`
3. Create tunnel: `ngrok http 3000`
4. Use ngrok URL as webhook endpoint

### Webhook Testing Checklist

- [ ] Verify authentication header validation
- [ ] Handle all event types
- [ ] Return 200 status quickly
- [ ] Process events asynchronously if needed
- [ ] Log all received webhooks
- [ ] Implement idempotency (handle duplicate events)
- [ ] Set up monitoring and alerting

## Best Practices

1. **Acknowledge quickly**: Return 200 immediately, process asynchronously
2. **Implement idempotency**: Store and check `eventId` to prevent duplicate processing
3. **Log everything**: Keep detailed logs for debugging
4. **Handle failures gracefully**: Implement queue for failed processing
5. **Monitor webhook health**: Alert on repeated failures
6. **Validate payload**: Ensure required fields exist before processing
7. **Use HTTPS**: Always use SSL/TLS for webhook endpoints
8. **Implement timeout**: Set reasonable timeout for webhook processing