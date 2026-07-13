# Training Plan Creation

This guide covers all required and optional parameters for creating personalized training plans through the AI Endurance Partner API.

## Overview

Training plan creation involves multiple API calls to set up:
1. User profile
2. Goal event
3. Performance predictions
4. Training availability
5. Optional zone configurations

## Required Parameters

### 1. User Profile (`/usercore_partner/`)

**Required fields vary by user type:**

#### For Runners and Cyclists
```json
{
  "user_name": "John Doe",
  "user_type": "Runner",  // or "Cyclist"
  "birthyear": 1985,
  "gender": "M",  // or "F"
  "units": "Metric",  // or "Imperial"
  "weight_kg": 75,
  "hours_week": 8,
  "do_use_running_power": false
}
```

#### For Triathletes
```json
{
  "user_name": "Jane Smith",
  "user_type": "Triathlete",
  "birthyear": 1990,
  "gender": "F",
  "units": "Metric",
  "weight_kg": 65,
  "hours_week_tri_ride": 4,
  "hours_week_tri_run": 3,
  "hours_week_tri_swim": 2,
  "do_use_running_power": false
}
```

### 2. Goal Event (`/goal_event_partner/`)

```json
{
  "event_type": "Marathon",
  "event_date": "2024-10-15",
  "user": 12345  // user ID from usercore_partner
}
```

### 3. Predictions (`/prediction_partner/`)

```json
{
  "discipline": "Ultra Endurance Power",
  "weight": 0.8,
  "user": 12345,
  "goal_event": 678  // goal_event ID
}
```

### 3b. Secondary Goal Events (`/secondary_goal_event_partner/`)

Optional B/C-priority events (e.g. tune-up races) that hang off the primary goal
event. FK fields are hyperlinks to the **first-party** routes (not `_partner`):
reference the primary via `/api/goal_event/<id>/` and the user via
`/api/usercore/<id>/`. The response `url` is the first-party
`/api/secondary_goal_event/<id>/`.

```json
{
  "event_type": "FTP",
  "event_date": "2025-08-01",
  "priority": "B",              // "B" or "C" ("A" is the primary)
  "custom_name": "Tune-up race",
  "user": "https://aiendurance.xyz/api/usercore/12345/",
  "goal_event": "https://aiendurance.xyz/api/goal_event/678/"
}
```

Predictions attach via `/secondary_prediction_partner/`, whose `goal_event` is
the secondary's first-party URL:

```json
{
  "discipline": "FTP",
  "weight": 0.5,
  "user": "https://aiendurance.xyz/api/usercore/12345/",
  "goal_event": "https://aiendurance.xyz/api/secondary_goal_event/901/"
}
```

Delete a secondary with `DELETE /secondary_goal_event_partner/<id>/`; its
prediction is removed by cascade. Secondaries hang off the current primary —
replacing the primary orphans old secondaries (only those under the latest
primary are planned).

Once the primary (A) event passes, AIE proposes promoting each eligible
upcoming `B` event to become the new A via a
[`promote_post_a_b_event`](User-Notifications#promote-post-a-b-event)
notification. Accepting one re-parents the remaining post-A secondaries to the
new primary automatically, so the orphaning caveat above does not apply to
promotion.

> **The API does not validate secondary-event dates — the partner must.** The
> backend accepts any date. Enforce client-side: `priority` is `B` or `C`; the
> date is in the future; `B` ≤ ~16 months out, `C` effectively unlimited; and no
> secondary within the 14 days before the primary (its taper window).

**Plan effect:** a `B` event inserts a mini-taper + recovery ride and clears
workouts around the date; a `C` event clears just that day (±1). Changes apply on
the next plan search (`/task_partner/` with `do_find_plan`).

### 4. Weekly Availability (`/availability_week_partner/`)

Related fields are hyperlinks, not bare IDs (the API uses hyperlinked
serializers). Reference the user by their usercore URL:

```json
{
  "user": "https://aiendurance.xyz/api/usercore/12345/"
}
```

The response includes the created week's `url`; use it as the
`availability_week` reference below.

### 5. Daily Availability (`/availability_day_partner/`)

```json
{
  "day_int": 0,  // 0=Monday, 6=Sunday
  "act_type": "Run",
  "hours": 2.5,
  "user": "https://aiendurance.xyz/api/usercore/12345/",
  "availability_week": "https://aiendurance.xyz/api/availability_week/901/"
}
```

> **Submit a complete week.** Plan generation only uses an availability week
> that covers **every weekday for every discipline** — i.e. 7 days ×
> `{Ride, Run, Swim, Strength_Other}` = **28 day rows** (a 21-row
> Ride/Run/Swim week is also accepted). An incomplete week is treated as
> inconsistent and dropped, and the planner falls back to default
> (all-days-available) availability. For a single-sport athlete, send the full
> grid and set the unused disciplines to `0` hours.

> **`hours: 0` vs blocked days.** A day at `0` hours is respected for normal
> training (no workouts are placed there), but it is **not** an absolute block:
> during the taper (the final days before a goal event) the planner may still
> place race-prep workouts on a 0-hour day. To hard-block a date so nothing is
> ever scheduled on it (taper included), use `/blocked_day_partner/` instead.

## Optional Parameters

### Training Zones (`/usercore_partner/`)

Zones can be set manually or determined automatically by the system.

#### Cycling and Running Zones (Pace-based)
```json
{
  "zones": {
    "Ride": {
      "Endurance": 234.17,
      "Tempo": 249.38,
      "Threshold": 285.01,
      "VO2Max": 338.45,
      "Anaerobic": null
    },
    "Run": {
      "Endurance": 3.82,  // meters/second
      "Tempo": 4.03,
      "Threshold": 4.27,
      "VO2Max": 4.67,
      "Anaerobic": null
    }
  }
}
```

#### Running Power Zones
```json
{
  "zones_run_power": {
    "Endurance": 234.17,
    "Tempo": 249.38,
    "Threshold": 285.01,
    "VO2Max": 338.45,
    "Anaerobic": null
  }
}
```

**Note:** 
- If `do_use_running_power = true` and `can_use_running_power = true`, the system uses `zones_run_power`
- Otherwise, it uses pace-based zones from `zones["Run"]`
- Swimming zones are automatically derived from critical swim speed

## Output Parameters

After successful training plan creation, the API returns:

### Key Output Fields

| Field | Description |
|-------|-------------|
| `zwift_zip` | Base64 encoded ZIP file with Zwift workouts (.zwo) |
| `zwift_dfa_ramp_zip` | DFA alpha 1 ramp test for Zwift |
| `zones` | Calculated training zones |
| `zones_run_power` | Running power zones (if applicable) |
| `intensity_distrib_plan` | Intensity distribution for the plan |
| `can_optimize_endurance_thresholds` | Whether thresholds can be optimized |
| `can_use_running_power` | Whether running power is available |
| `critical_swim_speed` | CSS for swimming workouts |
| `use_good_athletes_<user_type>` | Indicates if generic model was used |
| `*_<user_type>_cverror_percent` | Prediction error percentages |

## Complete Workflow Example

### Step 1: Create User
```bash
curl -X POST https://aiendurance.xyz/api/usercore_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "user_name": "Test Athlete",
    "user_type": "Runner",
    "birthyear": 1985,
    "gender": "M",
    "units": "Metric",
    "weight_kg": 75,
    "hours_week": 8,
    "do_use_running_power": false
  }'
```

### Step 2: Set Goal Event
```bash
curl -X POST https://aiendurance.xyz/api/goal_event_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "Marathon",
    "event_date": "2024-10-15",
    "user": 12345
  }'
```

### Step 3: Configure Predictions
```bash
curl -X POST https://aiendurance.xyz/api/prediction_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "discipline": "Ultra Endurance Power",
    "weight": 0.8,
    "user": 12345,
    "goal_event": 678
  }'
```

### Step 4: Set Weekly Availability
```bash
curl -X POST https://aiendurance.xyz/api/availability_week_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "user": "https://aiendurance.xyz/api/usercore/12345/"
  }'
```

### Step 5: Set Daily Availability (for each day)
```bash
curl -X POST https://aiendurance.xyz/api/availability_day_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "day_int": 0,
    "act_type": "Run",
    "hours": 2,
    "user": "https://aiendurance.xyz/api/usercore/12345/",
    "availability_week": "https://aiendurance.xyz/api/availability_week/901/"
  }'
```

### Step 6: Trigger Plan Generation
```bash
curl -X POST https://aiendurance.xyz/api/task_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "do_find_plan": true,
    "is_update": false,
    "user_id": "12345"
  }'
```

## Zone Calculation

If zones are not provided, the system automatically calculates them based on:
- User's historical activity data
- FTP tests for cycling
- Time trials for running
- ML model predictions

## Best Practices

1. **Always provide accurate user data** - Age, weight, and training hours significantly impact plan quality
2. **Set realistic goals** - Event date should allow sufficient training time
3. **Configure availability accurately** - Daily availability ensures workouts fit the athlete's schedule
4. **Use running power when available** - Provides more precise training targets
5. **Monitor zone updates** - Zones should be updated based on performance improvements

## Validation Rules

- `birthyear`: Must be between 1920 and current year - 10
- `weight_kg`: Must be between 30 and 200
- `hours_week`: Must be between 1 and 30
- `event_date`: Must be at least 2 weeks in the future
- Zone values must be positive numbers in ascending order