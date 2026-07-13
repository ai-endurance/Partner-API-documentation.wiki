# User Notifications

AI Endurance generates notifications for important training adaptations that require user confirmation. This ensures athletes remain in control of their training plans while benefiting from AI-driven insights.

## Notification Lifecycle & Deduplication

Each notification carries an `accepted` field that tracks its state:

- `null` — pending (awaiting the user's decision)
- `true` — accepted
- `false` — declined

AI Endurance keeps **at most one live (`accepted=null`) notification per `identifier` per user**. When a newer proposal of the same type arises, AIE deletes the prior pending one and creates a new one — it emits a `notification_created` event for the **new** notification only, and **no deletion or cancellation event** for the old one.

Partners should therefore:

1. **Show only `accepted=null` notifications** — already-actioned ones are terminal and not relevant to display.
2. **Collapse same-type duplicates** — on a new `notification_created`, supersede (hide or remove) any older still-pending notification with the same `identifier`, so the user sees a single, latest proposal per type.
3. **Treat `accepted != null` as final** — once a notification is accepted or declined, it does not change again.

Skipping step 2 leads to multiple pending notifications of the same type accumulating on the partner side, since AIE never signals the deletion of the superseded ones.

> **Exception — `promote_post_a_b_event`.** This is the one identifier where more than one live notification per user is expected. After the primary (A) event passes, AIE raises one proposal **per eligible upcoming B event**, so several can be pending at once under the same passed A. For this type, deduplicate on the proposed B event (`data_json.promote_secondary_goal_event_id`), **not** on the `identifier`. Two additional behaviours are specific to it:
> - When the user accepts one proposal, AIE promotes that B and **deletes the remaining pending `promote_post_a_b_event` proposals for the same passed A** — again with no deletion event. Collapse those siblings locally on accept.
> - Pending or declined proposals are cleaned up after roughly 7 days and may be **re-created later for the same B under a new notification id**; deduplicating on the B event (above) keeps that from showing as a duplicate.

## Notification Flow

The notification system follows a four-step process:

```mermaid
sequenceDiagram
    AI Endurance->>Partner: 1. Webhook: notification_created
    Partner->>AI Endurance: 2. GET /notification_partner/
    Partner->>User: 3. Display notification
    User->>Partner: Confirm/Decline
    Partner->>AI Endurance: 4. POST /task_partner/ (if confirmed)
```

### Step 1: Webhook Notification

AI Endurance sends a webhook when a notification is created:

```json
{
  "eventType": "notification_created",
  "userId": "user_123",
  "notificationId": "notif_456",
  "eventId": "evt_789"
}
```

### Step 2: Fetch Notification Details

Retrieve the notification content:

```bash
GET /notification_partner/?user=123
```

Response:
```json
{
  "id": "notif_456",
  "identifier": "update_zones_alpha_Ride",
  "title": "Zone Update Recommended",
  "description": "Based on your recent DFA alpha 1 measurements, we recommend updating your cycling zones.",
  "data_json": {
    "Endurance": 200,
    "Tempo": 220,
    "Threshold": 250,
    "VO2Max": 270,
    "Anaerobic": null
  },
  "created": "2024-01-15T10:00:00Z"
}
```

### Step 3: Present to User

Display the notification with clear options to accept or decline.

### Step 4: Send User Response

If the user confirms, send the adaptation request:

```bash
POST /task_partner/
{
  "do_adapt_plan": true,
  "user_id": "user_123",
  "data_json": {
    "Endurance": 200,
    "Tempo": 220,
    "Threshold": 250,
    "VO2Max": 270,
    "Anaerobic": null
  }
}
```

## Notification Types

### Zone Updates

**Identifiers:** `update_zones_alpha_Ride`, `update_zones_alpha_Run`, `update_zones_test_Ride`, `update_zones_test_Run`

**Purpose:** Recommend updated training zones. The `alpha_*` variants are derived from the user's DFA alpha 1 (HRV) data; the `test_*` variants are derived from a detected FTP/threshold test. The `test_*` variant takes precedence — when both an `alpha_*` and a `test_*` update exist for the same discipline (`Ride` or `Run`), present only the `test_*` one. Both variants share the same `data_json` shape and accept flow below.

**Example data_json:**
```json
{
  "Endurance": 200,
  "Tempo": 220,
  "Threshold": 250,
  "VO2Max": 270,
  "Anaerobic": null
}
```

**Implementation (zone updates do _not_ use `do_adapt_plan`):**

On accept, apply the proposed zones in two steps:

1. PATCH the new zones onto the user, preserving other disciplines:
   ```bash
   PATCH /usercore_partner/{user_id}/
   { "zones": { "Ride": { "Endurance": 200, "Tempo": 220, "Threshold": 250, "VO2Max": 270, "Anaerobic": null }, "Run": { ... } } }
   ```
2. Trigger a recompute of the future workouts against the new zones:
   ```bash
   POST /task_partner/
   { "update_zones": true, "user_id": "user_123" }
   ```

AI Endurance then recomputes the future workouts and emits an
[`update_zones_complete`](Webhooks-and-Events#update-zones-complete) webhook (with
`planId`) when finished — refetch the workouts at that point. Updates affect all
future workouts; historical data remains unchanged.

### Not On Track - New Plan

**Identifier:** `not_on_track_new_plan`

**Purpose:** User has deviated significantly from plan, suggesting a restart

**Example data_json:**
```json
{}
```

**User message example:**
> "You haven't been following your training plan consistently. Would you like to generate a new plan based on your current fitness?"

**Implementation:**
- Triggers complete plan regeneration if confirmed
- Considers recent training history
- Maintains same goal event

### Not Recovered

**Identifier:** `not_recovered`

**Purpose:** User's recovery metrics indicate they're not ready for planned workout

**Example data_json:**
```json
{
  "to_delete": {
    "to_delete_pk": "workout_123"
  }
}
```

**User message example:**
> "Your recovery metrics suggest you need more rest. We recommend skipping today's workout."

**Implementation:**
- On accept, echo the `data_json` back via `do_adapt_plan`:
  ```bash
  POST /task_partner/
  { "do_adapt_plan": true, "user_id": "user_123", "to_delete": { "to_delete_pk": "workout_123" } }
  ```
- `do_adapt_plan` is applied **asynchronously**. AI Endurance removes the workout, rebalances the plan, and emits an [`adapt_plan_complete`](Webhooks-and-Events#adapt-plan-complete) webhook (with `planId`) when finished — refetch the workouts then, **not** on the POST response.
- Based on HRV, resting HR, and soreness data

### Missed Workout

**Identifier:** `missed_workout`

**Purpose:** User didn't complete yesterday's planned workout

**Example data_json:**
```json
{
  "to_switch": {
    "to_switch_pk": "workout_yesterday",
    "to_be_switched_against_pk": "workout_today"
  }
}
```

**User message example:**
> "You missed yesterday's workout. Would you like to swap it with today's easier session?"

**Implementation:**
- Swaps two workouts in the plan
- Maintains weekly training load
- Preserves key sessions near goal event

### Too Much Interval Work

**Identifier:** `too_much_interval_work`

**Purpose:** The athlete has done substantially more high-intensity interval work than the plan called for while still having endurance volume to spare. AI Endurance proposes replacing an upcoming interval session with an endurance session.

**Example data_json:**
```json
{
  "to_delete": {
    "to_delete_pk": "workout_123"
  },
  "to_create": {
    "act_type": "Ride",
    "date": "2024-01-15",
    "duration": 3600
  }
}
```

**User message example:**
> "You've been doing a lot of interval work lately. We recommend swapping an upcoming interval session for endurance."

**Implementation:**
- On accept, echo the `data_json` back via `do_adapt_plan` (same flow as `not_recovered`). AI Endurance's adapt-plan dispatcher routes on the `to_delete`/`to_create` blocks present in the blob:
  ```bash
  POST /task_partner/
  { "do_adapt_plan": true, "user_id": "user_123", "to_delete": { ... }, "to_create": { ... } }
  ```
- Replaces the targeted interval workout with the proposed endurance workout; historical data remains unchanged.
- Like `not_recovered`, `do_adapt_plan` is applied **asynchronously** — AI Endurance emits an [`adapt_plan_complete`](Webhooks-and-Events#adapt-plan-complete) webhook (with `planId`) once the workouts are recomputed; refetch them then, not on the POST response.

### Promote Post-A B Event

**Identifier:** `promote_post_a_b_event`

**Purpose:** The athlete's primary (A) goal event has passed and an upcoming secondary (B) event is at least 14 days out, so it can become the new A event. AI Endurance proposes promoting that B: on accept it creates a new primary goal event from the B, moves the B's predictions onto it, re-parents the remaining post-A secondary (B/C) events to the new primary, and triggers a full replan. See [Secondary Goal Events](Training-Plan-Creation#3b-secondary-goal-events-secondary_goal_event_partner) for how secondaries relate to the primary.

One proposal is raised **per eligible B event**, so several can be pending at once under the same passed A — deduplicate on `promote_secondary_goal_event_id` (see [Notification Lifecycle & Deduplication](#notification-lifecycle--deduplication)).

**Example data_json:**
```json
{
  "passed_goal_event_id": 123,
  "promote_secondary_goal_event_id": 456,
  "promote_secondary_goal_event_date": "2026-08-15",
  "post_a_secondary_goal_event_ids": [456, 457],
  "mode": "per_b_event"
}
```
After a successful promotion the notification's `data_json` additionally carries `"processed": true` and `"new_goal_event_id": <pk>` (the pk of the newly created A event) — re-`GET` the notification to read these.

**User message example:**
> "Your A event on 2026-06-30 has passed. Promote your 2026-08-15 event to your new A event and refresh your plan."

**Implementation:**
- Unlike the adapt types, do **not** echo `data_json`. Send the notification id back:
  ```bash
  POST /task_partner/
  { "do_promote_post_a_b_event": true, "user_id": "user_123", "notification_id": "notif_456" }
  ```
- This action is **synchronous**: AI Endurance holds the response until the promotion has been applied (up to ~60s). Outcomes:
  - `200` `{ "status": "success", "result": "Post-A promotion complete. New A goal event created with pk=<n>" }`
  - `400` `{ "status": "error", "message": "FAIL: ..." }` — the promotion did not happen (e.g. the B event no longer exists, or the proposal was already processed).
  - `404` — no such `promote_post_a_b_event` notification for this partner's `user_id`.
- After a `200`: re-`GET /notification_partner/<id>/` for `new_goal_event_id`, refetch `GET /goal_event_partner/<new_goal_event_id>/` to mirror the new primary, and remove the sibling `promote_post_a_b_event` proposals for the same passed A locally (AIE has already deleted them server-side, without an event).
- The replan runs **asynchronously** — wait for the [`find_plan_complete`](Webhooks-and-Events#plan-finding-complete) webhook before refetching workouts, not on the POST response.

## Implementation Examples

### React Component

```jsx
function NotificationHandler({ userId }) {
  const [notifications, setNotifications] = useState([]);

  useEffect(() => {
    // Fetch notifications on mount
    fetchNotifications(userId);
  }, [userId]);

  const handleNotification = async (notification, accepted) => {
    if (!accepted) {
      // Mark as dismissed locally
      dismissNotification(notification.id);
      return;
    }

    // Send adaptation based on type
    const payload = {
      do_adapt_plan: true,
      user_id: userId,
      ...notification.data_json
    };

    try {
      await postToTaskPartner(payload);
      
      // Update UI based on notification type
      switch(notification.identifier) {
        case 'update_zones_alpha_Ride':
        case 'update_zones_alpha_Run':
          await updateUserZones(notification.data_json);
          break;
        case 'not_on_track_new_plan':
          await triggerPlanRegeneration();
          break;
        case 'missed_workout':
          await refreshTrainingCalendar();
          break;
      }
      
      dismissNotification(notification.id);
    } catch (error) {
      console.error('Failed to apply adaptation:', error);
    }
  };

  return (
    <div>
      {notifications.map(notif => (
        <NotificationCard
          key={notif.id}
          notification={notif}
          onAccept={() => handleNotification(notif, true)}
          onDecline={() => handleNotification(notif, false)}
        />
      ))}
    </div>
  );
}
```

### Python Handler

```python
class NotificationHandler:
    def __init__(self, api_client):
        self.api = api_client
    
    def process_notification(self, notification_id, user_id):
        # Fetch notification details
        notification = self.api.get(
            f'/notification_partner/?user={user_id}'
        )
        
        # Present to user (pseudo-code)
        user_response = present_to_user(
            title=notification['title'],
            text=notification['description'],
            data=notification['data_json']
        )
        
        if user_response == 'accepted':
            self.apply_adaptation(notification, user_id)
    
    def apply_adaptation(self, notification, user_id):
        identifier = notification['identifier']
        data_json = notification['data_json']
        
        # Handle zone updates
        if identifier.startswith('update_zones_alpha_'):
            sport = identifier.split('_')[-1]
            self.update_zones(user_id, sport, data_json)
            
            # Also send to task_partner
            self.api.post('/task_partner/', {
                'do_adapt_plan': True,
                'user_id': user_id,
                **data_json
            })
        
        # Handle other notification types
        elif identifier == 'not_recovered':
            self.api.post('/task_partner/', {
                'do_adapt_plan': True,
                'user_id': user_id,
                'to_delete': data_json['to_delete']
            })
        
        # ... handle other types
    
    def update_zones(self, user_id, sport, zones):
        # Update user zones via PATCH
        if sport == 'Ride':
            self.api.patch(f'/usercore_partner/{user_id}/', {
                'zones': {'Ride': zones}
            })
        elif sport == 'Run':
            # Check if using power or pace
            user = self.api.get(f'/usercore_partner/{user_id}/')
            if user['do_use_running_power']:
                self.api.patch(f'/usercore_partner/{user_id}/', {
                    'zones_run_power': zones
                })
            else:
                self.api.patch(f'/usercore_partner/{user_id}/', {
                    'zones': {'Run': zones}
                })
```

## Best Practices

### User Experience

1. **Clear messaging**: Explain why the adaptation is recommended
2. **Show impact**: Display how accepting will change their plan
3. **Allow dismissal**: Users should be able to decline without penalty
4. **Batch notifications**: Group related notifications when possible
5. **Timing**: Present notifications at appropriate times (not during workouts)

### Technical Implementation

1. **Queue notifications**: Don't interrupt active sessions
2. **Store responses**: Log user decisions for ML improvement
3. **Handle expiry**: Old notifications may no longer be relevant
4. **Retry logic**: Handle network failures gracefully
5. **Validate data**: Ensure data_json is complete before processing

### Notification Priority

High priority (show immediately):
- `not_recovered` - Safety concern
- `update_zones_*` - Performance impact

Medium priority (show soon):
- `missed_workout` - Plan adjustment
- `too_much_interval_work` - Plan adjustment
- `not_on_track_new_plan` - Major change
- `promote_post_a_b_event` - Major change

## Testing

### Test Scenarios

1. **Zone Update Flow**
   - Trigger DFA measurement
   - Verify notification creation
   - Test accept/decline paths
   - Confirm zone updates applied

2. **Missed Workout Flow**
   - Skip planned workout
   - Wait for notification (usually next day)
   - Test workout swap
   - Verify calendar updates

3. **Recovery Alert Flow**
   - Submit poor recovery metrics
   - Receive not_recovered notification
   - Test workout deletion
   - Verify plan adjustments

## Recovery Check-in Lifecycle

Recovery check-ins drive a specific webhook sequence that partners can rely on for synchronization:

1. **Partner submits a check-in** via `POST /task_partner/` with `do_receive_recovery_data: true`. For dates within the last 2 days AIE recomputes the recovery model and runs the readiness evaluation; for older dates AIE just stores the metric.
2. **`recovery_model_ready`** (optional) — fired when the recovery model is recomputed.
3. **`notification_created`** (optional) — fired only if AIE proposes an adaptation. The most common identifier in this flow is `not_recovered` (skip today's workout); zone-update identifiers can also fire here.
4. **`recovery_evaluation_complete`** (always) — terminal event for the check-in. Once received, no further events are coming for this evaluation.

If the partner sees `recovery_evaluation_complete` without an intervening `notification_created`, AIE has determined no adaptation is needed and training should proceed as planned.

### Acting on a `not_recovered` proposal

When the partner's user accepts the proposal, echo the notification's `data_json` back to AIE:

```bash
POST /task_partner/
{
  "do_skip_workout": true,
  "user_id": "user_123",
  "workout_pk": "<to_delete.to_delete_pk from data_json>"
}
```

AIE never auto-applies adaptations — every proposal requires explicit partner confirmation via `/task_partner/`.

### Debugging Tips

- Log all notification webhooks
- Store notification state locally
- Track user response rates
- Monitor adaptation success rates
- Implement notification replay for testing