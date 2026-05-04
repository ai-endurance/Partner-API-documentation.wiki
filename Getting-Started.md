# Getting Started

This guide will help you set up your account and make your first API calls to the AI Endurance Partner API.

## Prerequisites

Before you begin, you'll need:
- A partner account with AI Endurance
- Your Partner ID
- Your API authentication key

## Account Setup

### Step 1: Create an AI Endurance Account

1. Navigate to [https://aiendurance.com](https://aiendurance.com)
2. Create a new account with your email address
3. Verify your email address

### Step 2: Request API Access

1. Send an email to **markus@aiendurance.com** requesting partner API access
2. Include the following information:
   - Your AI Endurance account email address
   - Your company/organization name
   - Intended use case for the API

### Step 3: Access ReDoc Documentation

Once your access is granted:
1. Log in at [https://aiendurance.xyz/admin/](https://aiendurance.xyz/admin/)
2. Access the interactive ReDoc documentation
3. Your Partner ID and API key will be provided

## Authentication

All API requests require authentication using HTTP headers:

```http
POST https://aiendurance.xyz/api/usercore_partner/
Headers:
  PARTNER-ID: your_partner_id
  Authorization: Bearer your_api_key
  Content-Type: application/json
```

### Example Authentication (cURL)

```bash
curl -X POST https://aiendurance.xyz/api/usercore_partner/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"user_name": "John Doe", ...}'
```

### Example Authentication (Python)

```python
import requests

headers = {
    'PARTNER-ID': 'your_partner_id',
    'Authorization': 'Bearer your_api_key',
    'Content-Type': 'application/json'
}

response = requests.post(
    'https://aiendurance.xyz/api/usercore_partner/',
    headers=headers,
    json=payload
)
```

### Example Authentication (JavaScript)

```javascript
const headers = {
  'PARTNER-ID': 'your_partner_id',
  'Authorization': 'Bearer your_api_key',
  'Content-Type': 'application/json'
};

fetch('https://aiendurance.xyz/api/usercore_partner/', {
  method: 'POST',
  headers: headers,
  body: JSON.stringify(payload)
})
.then(response => response.json())
.then(data => console.log(data));
```

## Making Your First API Call

Let's create a user profile as your first API call:

### Create User Profile

**Endpoint:** `POST /usercore_partner/`

**Required Parameters:**
```json
{
  "user_name": "John Doe",
  "user_type": "Runner",
  "birthyear": 1985,
  "gender": "M",
  "units": "Metric",
  "weight_kg": 75,
  "hours_week": 8,
  "do_use_running_power": false
}
```

**Response:**
```json
{
  "id": 12345,
  "user_name": "John Doe",
  "zones": {
    "Run": {
      "Endurance": 3.82,
      "Tempo": 4.03,
      "Threshold": 4.27,
      "VO2Max": 4.67,
      "Anaerobic": null
    }
  },
  ...
}
```

## Common Integration Patterns

### 1. User Onboarding Flow

1. Create user profile (`POST /usercore_partner/`)
2. Set goal event (`POST /goal_event_partner/`)
3. Configure predictions (`POST /prediction_partner/`)
4. Set weekly availability (`POST /availability_week_partner/`)
5. Set daily availability (`POST /availability_day_partner/`)
6. Send FIT files (`POST /fit_partner_ping/`)
7. Complete bulk transfer (`POST /task_partner/`)

### 2. Daily Activity Sync

1. Send FIT file notification (`POST /fit_partner_ping/` with priority=1)
2. Wait for processing webhook
3. Fetch updated activity details

### 3. Training Plan Updates

1. Request new plan (`POST /task_partner/` with do_find_plan=true)
2. Wait for plan generation webhook
3. Fetch plan details and workouts

## Rate Limits

All limits are per-user (scoped by the AI Endurance user the request acts on, identified via `PARTNER-ID` + `user_id`).

- General partner endpoints: 1000 requests per hour
- Task partner endpoint (`/task_partner/`): 5000 requests per hour
- FIT file ping endpoint (`/fit_partner_ping/`): 1000 requests per minute
- GPT workout endpoint: 10 requests per day

The `/task_partner/` limit is sized to comfortably support recovery-history backfill: a 60-day Oura import sends 60 sequential POSTs and stays well under the throttle. If you need to backfill across many users in parallel, pace requests at ≤ 10/sec per user to leave headroom.

## Error Handling

Common HTTP status codes:

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request parameters
- `401 Unauthorized` - Invalid authentication
- `404 Not Found` - Resource not found
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error

## Next Steps

- Explore [API Endpoints](API-Endpoints) for complete endpoint documentation
- Learn about [Training Plan Creation](Training-Plan-Creation)
- Set up [Webhooks & Events](Webhooks-and-Events) for real-time updates
- Implement [User Notifications](User-Notifications) for adaptive training