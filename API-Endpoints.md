# API Endpoints

Complete reference for all AI Endurance Partner API endpoints.

## Base URL

All endpoints use the base URL: `https://aiendurance.xyz/api/`

## ReDoc Documented Endpoints

These endpoints are fully documented in the ReDoc interface at [https://aiendurance.xyz/admin/](https://aiendurance.xyz/admin/)

### Core Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/usercore_partner/` | GET, POST, PATCH | User profile management |
| `/goal_event_partner/` | GET, POST, PATCH | Goal event configuration |
| `/prediction_partner/` | GET, POST, PATCH | Performance predictions |
| `/secondary_goal_event_partner/` | GET, POST, DELETE | Secondary (B/C) goal events |
| `/secondary_prediction_partner/` | GET, POST, DELETE | Secondary-event predictions |
| `/availability_week_partner/` | GET, POST, PATCH | Weekly training availability |
| `/availability_day_partner/` | GET, POST, PATCH | Daily training availability |
| `/training_plan_partner/` | GET, POST, PATCH | Training plan management |
| `/future_workout_static_partner/` | GET | Future workout details (read-only — reschedule a workout via `/task_partner/` with `do_change_workout_date: true`) |
| `/recovery_prediction_partner/` | GET | Recovery predictions |

### Activity Detail Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/cycling_activity_detail_partner/` | GET | Cycling activity details |
| `/running_activity_detail_partner/` | GET | Running activity details |
| `/swimming_activity_detail_partner/` | GET | Swimming activity details |

The cycling activity detail response includes `power_is_from_hr`. AI Endurance
sets it `true` when the power is non-measured — either derived by its own
power-from-heart-rate model, or when an upload declared its power estimated
(`power_is_estimated` / `use_source_power`). Read it back to confirm how AIE
classified an activity's power.

### Recovery & Metrics Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/recovery_model_partner/` | GET | Recovery model data |
| `/recovery_metric_partner/` | GET | Recovery metrics (read-only — submit new metrics via `/task_partner/` with `do_receive_recovery_data: true`) |
| `/notification_partner/` | GET | User notifications |

## Filtering Options

Most GET endpoints support filtering by user or related entity:

### User-based Filtering
```
GET /usercore_partner/?user=123
GET /goal_event_partner/?user=123
GET /availability_week_partner/?user=123
GET /training_plan_partner/?user=123
GET /cycling_activity_detail_partner/?user=123
GET /running_activity_detail_partner/?user=123
GET /swimming_activity_detail_partner/?user=123
GET /recovery_model_partner/?user=123
GET /recovery_metric_partner/?user=123
GET /notification_partner/?user=123
```

### Related Entity Filtering
```
GET /prediction_partner/?goal_event=123
GET /availability_day_partner/?availability_week=123
GET /future_workout_static_partner/?plan=123
GET /recovery_prediction_partner/?plan=123
```

## Undocumented Endpoints

These endpoints are not listed in ReDoc but are available for use:

### FIT File Management

#### `/fit_partner_ping/` (POST)

Submit FIT file metadata for processing:

```json
{
  "activity_files": [{
    "file_type": "FIT",
    "activity_name": "Morning Run",
    "priority": 0,
    "user_id": "user_123",
    "source": "garmin",
    "overwrite_mode": false,
    "start_time_in_seconds": "1234567890",
    "callback_url": "https://example.com/fit/download/123",
    "summary_id": "garmin_summary_123",
    "power_is_estimated": false,
    "use_source_power": false
  }]
}
```

**Optional power-source fields** (both default `false`; omit them to keep the
existing behaviour — they are backward-compatible additions):

- `power_is_estimated` — set `true` when the activity's power is an estimate
  (e.g. derived from speed/heart rate) rather than from a power meter.
- `use_source_power` — set `true` to tell AI Endurance to use the uploaded power
  as-is instead of deriving power from heart rate. Send together with
  `power_is_estimated` to have AIE keep your estimated power but treat it as
  non-measured (excluded from power-meter-only analyses such as the power curve).

**`callback_url` options:**
- A download URL: `"callback_url": "https://example.com/fit/download/123"`
- Base64-encoded .fit binary: `"callback_url": "AGcGBBACAAAAAC4F..."` (max 50MB)

The system auto-detects whether the value is a URL or base64 content.

**Priority Levels:**
- `0`: Bulk import (onboarding)
- `1`: Single activity (real-time sync)

### Task Management

#### `/task_partner/` (POST)

Execute various tasks for user management:

**Bulk FIT Transfer Complete:**
```json
{
  "bulk_fit_transfer_complete": true,
  "source": "garmin",
  "is_initial_import": true,
  "user_id": "user_123"
}
```

**Request New Training Plan:**
```json
{
  "do_find_plan": true,
  "is_update": false,
  "user_id": "user_123"
}
```

**Re-train ML Model:**
```json
{
  "do_train_model": true,
  "user_id": "user_123"
}
```

**Skip Workout:**
```json
{
  "do_skip_workout": true,
  "user_id": "user_123",
  "workout_pk": "workout_456"
}
```

**Change Workout Date:**
```json
{
  "do_change_workout_date": true,
  "user_id": "user_123",
  "workout_pk": "workout_456",
  "workout_date": "2024-12-25"
}
```

Moves a planned (future) workout to a new day. `workout_date` is a `YYYY-MM-DD` calendar date; the workout is anchored at noon UTC on that day. AIE validates the move against the user's goal events and, on success, reorders the affected days and recomputes the nutrition model and downstream workout files.

Unlike the other `/task_partner/` actions (which queue work and return `200` immediately), this action is processed **synchronously** and returns the outcome so you can surface it to the user — for example, reverting a drag-and-drop when the move is rejected. The JSON response body carries a machine-readable `code`:

| HTTP | `code` | Meaning |
|------|--------|---------|
| 200 | `OK` | Move applied. `changed` is `true`, or `false` when the workout was already on that date. |
| 400 | `INVALID_DATE` | `workout_date` is missing or not a real calendar date. |
| 404 | `WORKOUT_NOT_FOUND` | No such future workout for this user (e.g. it was replanned). |
| 409 | `GOAL_EVENT_CONFLICT` | The target date is one of the user's goal events. |

Success response:
```json
{ "code": "OK", "changed": true, "message": "Workout Schedule updated" }
```

Conflict response (HTTP 409):
```json
{ "code": "GOAL_EVENT_CONFLICT", "message": "Cannot move workout to 2024-12-25 - conflicts with FTP goal event" }
```

**Promote a Post-A B Event to the New A Event:**
```json
{
  "do_promote_post_a_b_event": true,
  "user_id": "user_123",
  "notification_id": "notif_456"
}
```

Acts on a [`promote_post_a_b_event`](User-Notifications#promote-post-a-b-event) notification: promotes the secondary (B) event it names to the user's new primary (A) event, re-parents the remaining post-A secondaries, and triggers a replan. Unlike the adapt actions, this one takes the `notification_id` rather than an echoed `data_json`.

Like `do_change_workout_date`, it is processed **synchronously** — AIE holds the response until the promotion has been applied (up to ~60s):

| HTTP | Body | Meaning |
|------|------|---------|
| 200 | `{ "status": "success", "result": "Post-A promotion complete. New A goal event created with pk=<n>" }` | Promoted; a new primary goal event was created. |
| 400 | `{ "status": "error", "message": "FAIL: ..." }` | The promotion did not happen (e.g. the B event no longer exists, or the proposal was already processed). |
| 404 | — | No such `promote_post_a_b_event` notification for this partner's `user_id`. |

The replan runs asynchronously; wait for the [`find_plan_complete`](Webhooks-and-Events#plan-finding-complete) webhook before refetching workouts. See [Promote Post-A B Event](User-Notifications#promote-post-a-b-event) for the full flow.

**Delete Activity:**
```json
{
  "do_delete_activity": true,
  "user_id": "user_123",
  "summary_id": "garmin_summary_123",
  "act_type": "Ride"
}
```

Deletes a recorded activity you previously uploaded, identified by the `summary_id` you sent for it on `/fit_partner_ping/`. Use this when the user deletes the activity, or when it should no longer count toward training load (e.g. it was logged on an e-bike). After removing the activity AIE refreshes the user's recovery, plan progress and nutrition, and retrains the user's model — a delete has no FIT-import event to trigger that re-fit, so it is done here.

`act_type` selects which activity to look in — one of `Ride` (default), `Run`, `Swim` or `Other`; omit it for rides. Idempotent: a `summary_id` with no matching activity (for example one that was never uploaded) is a no-op and still returns `200`.

**Adaptive Plan Adjustment:**
```json
{
  "do_adapt_plan": true,
  "user_id": "user_123",
  "...": "data_json from notification"
}
```

**Recompute Workouts After a Zone Change:**
```json
{
  "update_zones": true,
  "user_id": "user_123"
}
```

Use after you PATCH new training zones to `/usercore_partner/{user_id}/` (e.g. the user entered their own zones). AIE recomputes the user's future workouts against the zones you supplied and fires the [`update_zones_complete`](Webhooks-and-Events#update-zones-complete) webhook when done, so you can refetch them.

**Reset Zones to AI Endurance Detection:**
```json
{
  "do_reset_zones": true,
  "user_id": "user_123"
}
```

Asks AIE to **re-detect** the user's training zones from its own data — discarding any partner-supplied (manual) zones — and rebuild their future workouts. Use this when a user switches their zone source back to AI Endurance. AIE fires the [`reset_zones_complete`](Webhooks-and-Events#reset-zones-complete) webhook when done; refetch both the freshly-detected zones (`GET /usercore_partner/{user_id}/`) and the recomputed workouts.

**Send Recovery Data:**
```json
{
  "do_receive_recovery_data": true,
  "calendar_date": "2024-01-15",
  "utc_offset": "0",
  "rmssd": "45",
  "hr_rest": "55",
  "arm_shoulder_soreness": "2",
  "core_soreness": "1",
  "leg_soreness": "3",
  "user_id": "user_123"
}
```

To submit historical recovery metrics in bulk (e.g. when a user just connected a wearable), send one POST per calendar date in chronological order. AIE deduplicates same-day metrics by taking `min(rmssd)` and `min(resting_hr)` across all rows for that day, so re-submitting the same date is safe and idempotent at the model-fitting layer.

For dates older than 2 days, AIE stores the metric without recomputing the recovery model, so backfilling is cheap. Recent dates trigger a full recovery evaluation and the corresponding webhook chain (`recovery_model_ready` → optional `notification_created` → terminal `recovery_evaluation_complete`).

**Rate limit:** `/task_partner/` is throttled at **5000 requests/hour per user**.

### Recovery Model

#### `/recovery_model_partner/` (GET)

Returns the user's recovery model (one per user, so filtering by user yields a
0- or 1-element list). Each result carries several parallel-array payloads
where every array is index-aligned to `date`:

| Field | Contents |
|-------|----------|
| `data` | Cardio recovery dict: `date`, `recovery` (0–100 score), `r_a1`, `r_rMSSD`, `r_hr_rest`, plus raw `rMSSD` / `hr_rest`. |
| `data_detail` | Superset of `data` that additionally carries the baseline and normal bands used to draw recovery trend charts (see below). |
| `data_ortho_ride` | Cycling orthopedic ("muscular") recovery dict: `date`, `recovery`, `driving_recovery`. |
| `last_recovery_computed` | Timestamp of the most recent recovery evaluation. |

**`data_detail` fields** — for both the rMSSD and resting-HR metrics, the
payload provides the raw daily value, a baseline series, and the mean /
standard deviation of the "normal" range:

| Field | Meaning |
|-------|---------|
| `date` | Calendar dates (`YYYY-MM-DD`), the shared x-axis. |
| `rMSSD` / `hr_rest` | Raw daily value (null on unmeasured days). |
| `rMSSD_baseline` / `hr_rest_baseline` | Smoothed baseline (trend line). |
| `rMSSD_normal` / `hr_rest_normal` | Centre of the normal range. |
| `rMSSD_normal_std` / `hr_rest_normal_std` | Std-dev of the normal range; a "normal" band spans `normal ± normal_std`. |
| `r_rMSSD` / `r_hr_rest` | Per-metric recovery score (0–100). |

Arrays may contain `null` on days a metric was not measured; treat
`data_detail` as authoritative for charting and `data` as a lighter summary.
The model is refreshed on every recovery evaluation and announced via the
[`recovery_model_ready`](Webhooks-and-Events#recovery-model-ready) webhook.

### Workout Generators

#### `/ess_workout/` (POST)

Generate workout by stress score or intensity time:

```json
{
  "user_id": null,
  "act_type": "Ride",
  "units": "Metric",
  "zones": {
    "Endurance": 231,
    "Tempo": 247,
    "Threshold": 291,
    "VO2Max": 356,
    "Anaerobic": null
  },
  "intensity_type": "Tempo",
  "ess": 180.0,
  "intensity_time": 1800,
  "repeats": 2
}
```

#### `/gpt_workout/` (POST)

Generate workout using GPT-4:

```json
{
  "user_id": null,
  "act_type": "Ride",
  "units": "Metric",
  "zones": {
    "Endurance": 231,
    "Tempo": 247,
    "Threshold": 291,
    "VO2Max": 356,
    "Anaerobic": null
  },
  "text_array": ["hard tempo workout"],
  "gptw_pk_history": null
}
```

## Response Formats

### Standard Success Response
```json
{
  "id": 12345,
  "created": "2024-01-15T10:00:00Z",
  "modified": "2024-01-15T10:00:00Z",
  ...
}
```

### Error Response
```json
{
  "error": "Invalid request",
  "detail": "Missing required field: user_name"
}
```

### Pagination Response
```json
{
  "count": 100,
  "next": "https://aiendurance.xyz/api/endpoint/?page=2",
  "previous": null,
  "results": [...]
}
```

## HTTP Methods

- **GET**: Retrieve resources
- **POST**: Create new resources
- **PATCH**: Partial update of existing resources
- **PUT**: Full update of existing resources (rarely used)
- **DELETE**: Remove resources (restricted)

## Request Headers

Required for all requests:
```http
PARTNER-ID: your_partner_id
Authorization: Bearer your_api_key
Content-Type: application/json
```

## Response Headers

Standard response headers:
```http
Content-Type: application/json
```

## Best Practices

1. **Use filtering** to reduce payload size
2. **Cache responses** when appropriate
3. **Handle pagination** for large result sets
4. **Implement exponential backoff** for retries
5. **Log all API interactions** for debugging
6. **Validate responses** before processing