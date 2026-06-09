# Webhooks and Events

AI Endurance sends webhook notifications to your configured endpoint when specific events occur. This enables real-time integration and responsive user experiences.

## Configuration

Webhooks are sent to your configured `event_url` with authentication via the `X-Api-Key` header. Contact AI Endurance to set up your `event_url` and `event_url_key`.

```http
POST https://your-domain.com/webhook-endpoint
Headers:
  X-Api-Key: your_event_url_key
  Content-Type: application/json
```

## Event Types

All webhook payloads include an `eventId` field. For task-based events (`bulk_fit_transfer_complete`, `do_find_plan`), you can pass your own `event_id` in the task request to `/task_partner/`, and it will be echoed back in the corresponding webhook — this lets you correlate requests with responses.

### Plan Finding Complete

Sent when training plan generation is finished.

```json
{
  "eventType": "find_plan_complete",
  "userId": "user_123",
  "planId": 456,
  "eventId": "evt_abc123"
}
```

**Fields:**
- `planId`: The ID of the created training plan (or `null` if no plan was found)
- `eventId`: If you passed an `event_id` in the original `do_find_plan` task request, it will be echoed back here

**When triggered:**
- After `do_find_plan` task completes successfully (the webhook is **not** sent if plan generation fails or is not triggered due to missing data)

**Next steps:**
- Fetch plan details: `GET /training_plan_partner/?user=123`
- Retrieve workouts: `GET /future_workout_static_partner/?plan=456` (using the `planId` from the webhook)

### Bulk FIT Import Complete

Sent when bulk activity import finishes processing.

```json
{
  "eventType": "bulk_fit_import_complete",
  "userId": "user_123",
  "eventId": "evt_def456"
}
```

**Fields:**
- `eventId`: If you passed an `event_id` in the original `bulk_fit_transfer_complete` task request, it will be echoed back here

**When triggered:**
- After processing all FIT files with priority=0
- Following `bulk_fit_transfer_complete` task via `POST /task_partner/`

**Next steps:**
- Fetch updated activity history
- Request training plan if `is_initial_import=true`

### Individual FIT File Import Complete

Sent when a single activity file is processed. This is the webhook you receive after submitting a FIT file via the `/fit_partner_ping/` endpoint with `priority: 1`.

#### How to Send a FIT File

When one of your users completes an activity, POST to:

```
POST https://aiendurance.xyz/api/fit_partner_ping/
```

**Headers:**
```http
PARTNER-ID: your_partner_id
Authorization: Bearer your_api_key
Content-Type: application/json
```

**Request body:**
```json
{
  "activity_files": [{
    "file_type": "FIT",
    "activity_name": "Morning Run",
    "priority": 1,
    "user_id": "user_123",
    "source": "garmin",
    "overwrite_mode": false,
    "start_time_in_seconds": "1234567890",
    "callback_url": "https://your-domain.com/fit/download/123",
    "summary_id": "garmin_summary_789"
  }]
}
```

**Key fields:**
- `priority`: Use `1` for individual/real-time activity sync. Use `0` for bulk imports (see [Bulk FIT Import Complete](#bulk-fit-import-complete)).
- `callback_url`: Either a URL where AI Endurance can download the FIT file, **or** the base64-encoded content of the raw .fit binary sent inline (max 50MB). The system auto-detects which format you're using.
- `summary_id`: Your unique identifier for this activity — it will be echoed back in the webhook so you can correlate the response.
- `start_time_in_seconds`: Unix timestamp of the activity start time (as a string).
- `user_id`: The AI Endurance user ID (the `id` returned when you created the user via `/usercore_partner/`).

#### Webhook You Receive

After AI Endurance processes the file, it sends this webhook to your `event_url`:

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
- `summaryId`: The `summary_id` you sent in the original `/fit_partner_ping/` request — use this to match the webhook to your original request.
- `actType`: `"Ride"`, `"Run"`, or `"Swim"`
- `actId`: The activity ID in AI Endurance — use this to fetch the activity details.

#### Fetching the Processed Activity

Once you receive the webhook, fetch the activity details based on `actType`:

| `actType` | Endpoint |
|-----------|----------|
| `Ride` | `GET https://aiendurance.xyz/api/cycling_activity_detail_partner/?user=USER_ID` |
| `Run` | `GET https://aiendurance.xyz/api/running_activity_detail_partner/?user=USER_ID` |
| `Swim` | `GET https://aiendurance.xyz/api/swimming_activity_detail_partner/?user=USER_ID` |

#### End-to-End Example (Python)

```python
import requests

PARTNER_ID = "your_partner_id"
API_KEY = "your_api_key"
BASE_URL = "https://aiendurance.xyz/api"

headers = {
    "PARTNER-ID": PARTNER_ID,
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json",
}

# Step 1: Send the FIT file when a user completes an activity
response = requests.post(
    f"{BASE_URL}/fit_partner_ping/",
    headers=headers,
    json={
        "activity_files": [{
            "file_type": "FIT",
            "activity_name": "Morning Run",
            "priority": 1,
            "user_id": "user_123",
            "source": "garmin",
            "overwrite_mode": False,
            "start_time_in_seconds": "1700000000",
            "callback_url": "https://your-domain.com/fit/download/123",
            "summary_id": "garmin_summary_789"
        }]
    },
)

# Step 2: AI Endurance processes the file and sends a webhook
# to your event_url with eventType "fit_import_complete"

# Step 3: In your webhook handler, fetch the activity details
def handle_fit_import_complete(webhook_data):
    user_id = webhook_data["userId"]
    act_type = webhook_data["actType"]

    endpoint_map = {
        "Ride": "cycling_activity_detail_partner",
        "Run": "running_activity_detail_partner",
        "Swim": "swimming_activity_detail_partner",
    }

    response = requests.get(
        f"{BASE_URL}/{endpoint_map[act_type]}/",
        headers=headers,
        params={"user": user_id},
    )
    return response.json()
```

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
  "summaryId": "/path/to/fitfile.fit",
  "eventId": "evt_mno345"
}
```

**Fields:**
- `summaryId`: The server-side file path of the corrupt FIT file (note: this is the internal file path, not the `summary_id` you originally sent)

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

### Update Zones Complete

Sent after AI Endurance finishes recomputing a user's future workouts following an accepted training-zone update.

```json
{
  "eventType": "update_zones_complete",
  "userId": "user_123",
  "planId": 456,
  "eventId": "evt_uvw567"
}
```

**Fields:**
- `planId`: The ID of the training plan whose future workouts were recomputed (or `null` if the user has no plan)

**When triggered:**
- After an `update_zones` task completes — i.e. after you PATCH new zones to `/usercore_partner/` and POST `/task_partner/` with `update_zones: true` (see [Zone Updates](User-Notifications#zone-updates))

**Next steps:**
- Refetch the recomputed workouts: `GET /future_workout_static_partner/?plan=456` (using the `planId` from the webhook)

### Reset Zones Complete

Sent after AI Endurance **re-detects** a user's training zones from its own data and rebuilds their future workouts, following a `do_reset_zones` request.

```json
{
  "eventType": "reset_zones_complete",
  "userId": "user_123",
  "planId": 456,
  "eventId": "evt_uvw568"
}
```

**Fields:**
- `planId`: The ID of the training plan whose future workouts were recomputed (or `null` if the user has no plan)

**When triggered:**
- After a `do_reset_zones` task completes — i.e. after you POST `/task_partner/` with `do_reset_zones: true` (typically when a user switches their zone source back to AI Endurance-detected)

**Next steps:**
- Refetch the freshly-detected zones: `GET /usercore_partner/{user_id}/` (the zones AIE re-detected differ from any manual zones you previously supplied)
- Refetch the recomputed workouts: `GET /future_workout_static_partner/?plan=456` (using the `planId` from the webhook)

### Adapt Plan Complete

Sent after AI Endurance finishes applying a plan adaptation the user accepted (e.g. an `not_recovered` or `too_much_interval_work` notification — see [User Notifications](User-Notifications)).

```json
{
  "eventType": "adapt_plan_complete",
  "userId": "user_123",
  "planId": 456,
  "eventId": "evt_uvw569"
}
```

**Fields:**
- `planId`: The ID of the training plan whose future workouts were recomputed (or `null` if the user has no plan)

**When triggered:**
- After a `do_adapt_plan` task completes — i.e. after you POST `/task_partner/` with `do_adapt_plan: true` (the accept action for adapt-plan notifications)

**Important:** `do_adapt_plan` is processed **asynchronously** — the `POST /task_partner/` returns `200` as soon as the request is queued, *before* the workouts are recomputed. Do **not** refetch workouts on the POST response; wait for this event. If the request cannot be applied (e.g. the referenced workout no longer exists), no `adapt_plan_complete` is sent.

**Next steps:**
- Refetch the recomputed workouts: `GET /future_workout_static_partner/?plan=456` (using the `planId` from the webhook)

### Recovery Model Ready

Sent when the recovery model has been recomputed.

```json
{
  "eventType": "recovery_model_ready",
  "userId": "user_123",
  "recoveryModelId": "recovery_901",
  "eventId": "evt_stu901"
}
```

**When triggered:**
- After a recent recovery check-in is ingested (within the last 2 days)
- Following significant training load changes

**Important:** `recovery_model_ready` is **not** the terminal event for a check-in — a `notification_created` event may follow if AIE decides to propose an adaptation. Wait on `recovery_evaluation_complete` (below) to know AIE has finished evaluating.

**Next steps:**
- Fetch recovery scores from `/recovery_model_partner/?user=123`
- For trend charts, read the per-day rMSSD / resting-HR series and their baseline/normal bands from that response's [`data_detail`](API-Endpoints#recovery-model) payload
- Update workout recommendations if needed

### Recovery Evaluation Complete

Sent at the end of every recovery model evaluation, after `recovery_model_ready` and any `notification_created` events triggered by the same check-in. This is the **terminal event** for the recovery flow — once you receive it, no further events are coming for this evaluation.

```json
{
  "eventType": "recovery_evaluation_complete",
  "userId": "user_123",
  "eventId": "evt_xyz234"
}
```

**When triggered:**
- After every full recovery evaluation (i.e. whenever AIE recomputes the recovery model and runs the readiness check)

**Use case:**
- Wait on this event to know AIE has finished evaluating a submitted check-in. If no `notification_created` arrived between the check-in submission and this event, AIE has determined no adaptation is needed — training should proceed as planned.

**Recovery check-in lifecycle (typical order):**
1. Partner POSTs to `/task_partner/` with `do_receive_recovery_data: true`
2. AIE may emit `recovery_model_ready` (model recomputed)
3. AIE may emit `notification_created` (e.g. `identifier=not_recovered`) if adaptation is proposed
4. AIE always emits `recovery_evaluation_complete` (terminal event)
5. On user accept, partner echoes `data_json` back to `/task_partner/` with the matching `do_*` action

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

### Delivery

Webhooks are sent as a single `POST` request. There is currently no automatic retry — if your endpoint is unreachable or returns an error, the webhook will not be re-sent. Make sure your endpoint is reliable and returns `200 OK` promptly.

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