# Workout Generators

AI Endurance provides two powerful workout generation endpoints that create structured training sessions in JSON format with optional Zwift compatibility.

## Overview

Two generation methods are available:
1. **ESS Workout** - Generate by stress score and/or intensity time
2. **GPT Workout** - Generate using natural language prompts

Both endpoints return:
- Structured workout steps in JSON
- Zwift-compatible .zwo files (base64 encoded)
- Calculated training stress scores

## ESS Workout Generator

Generate workouts by specifying exact training parameters.

### Endpoint

`POST /ess_workout/`

### Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `user_id` | string/null | Yes | User ID or null for generic |
| `act_type` | string | Yes | "Ride" or "Run" |
| `units` | string | Yes | "Metric" or "Imperial" |
| `zones` | object | Yes | Training zones (see below) |
| `intensity_type` | string | Yes | "Endurance", "Tempo", "Threshold", "VO2Max", "Anaerobic" |
| `ess` | float | No* | Target stress score |
| `intensity_time` | int | No* | Time at intensity (seconds) |
| `repeats` | int | No | Number of intervals (default: 1) |

*At least one of `ess` or `intensity_time` must be specified

### Zone Format

```json
{
  "zones": {
    "Endurance": 231,    // Upper bound in Watts (Ride) or m/s (Run)
    "Tempo": 247,
    "Threshold": 291,
    "VO2Max": 356,
    "Anaerobic": null    // Can be null
  }
}
```

### Example Request

```bash
curl -X POST https://aiendurance.xyz/api/ess_workout/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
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
  }'
```

### Response Format

```json
{
  "act_type": "Ride",
  "date": "2024-01-17T15:04:49.908588Z",
  "user_id": null,
  "future_workout_static_id": 1965565,
  "units": "Metric",
  "zones": {
    "Endurance": 231.89,
    "Tempo": 247.10,
    "Threshold": 291.03,
    "VO2Max": 356.63,
    "Anaerobic": 392.29
  },
  "steps": {
    "act_type": "Ride",
    "type": "Tempo",
    "duration_warmup": 600.0,
    "target_warmup_high": 231.89,
    "target_warmup_low": null,
    "duration_cooldown": 180.0,
    "target_cooldown_high": 231.89,
    "target_cooldown_low": null,
    "duration_add_endurance": 0,
    "target_add_endurance_high": 231.89,
    "target_add_endurance_low": null,
    "target_on_high": 247.10,
    "target_on_low": 231.89,
    "target_off_high": 185.52,
    "target_off_low": null,
    "duration_off": 300,
    "repeats": 2,
    "duration_on": 3360.0
  },
  "zwift_zip": "UEsDBBQAAAAIAJh4...AA",
  "ess": 179.0
}
```

## GPT-4 Workout Generator

Generate workouts using natural language descriptions.

### Endpoint

`POST /gpt_workout/`

### Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `user_id` | string/null | Yes | User ID or null for generic |
| `act_type` | string | Yes | "Ride" or "Run" |
| `units` | string | Yes | "Metric" or "Imperial" |
| `zones` | object | Yes | Training zones |
| `text_array` | array | Yes | List of prompt instructions |
| `gptw_pk_history` | string/null | No | Previous conversation ID for threading |

### Example Request

```bash
curl -X POST https://aiendurance.xyz/api/gpt_workout/ \
  -H "PARTNER-ID: your_partner_id" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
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
    "text_array": ["hard tempo workout with short intervals"],
    "gptw_pk_history": null
  }'
```

### Response Format

Similar to ESS workout with additional fields:

```json
{
  // ... same fields as ESS workout ...
  "text_array": ["hard tempo workout with short intervals"],
  "gptw_pk_history": "1234"  // Use for conversation threading
}
```

## Conversation Threading

The GPT workout generator supports iterative refinement through conversation threading.

### Initial Request

```json
{
  "text_array": ["hard tempo workout"],
  "gptw_pk_history": null
}
```

### Follow-up Request

```json
{
  "text_array": ["hard tempo workout", "with shorter intervals"],
  "gptw_pk_history": "1234"  // From previous response
}
```

### Example Conversation Flow

1. **User**: "Create a hard tempo workout"
   - Returns workout with 10-minute intervals

2. **User**: "Make the intervals shorter"
   - Returns modified workout with 5-minute intervals

3. **User**: "Add more recovery time"
   - Returns workout with longer rest periods

## Workout Steps Structure

The `steps` object contains all workout components:

### Warmup Phase
- `duration_warmup`: Time in seconds
- `target_warmup_high`: Upper power/pace limit
- `target_warmup_low`: Lower limit (null for steady)

### Main Set
- `target_on_high`: Work interval upper limit
- `target_on_low`: Work interval lower limit
- `duration_on`: Work interval duration
- `target_off_high`: Recovery interval upper limit
- `target_off_low`: Recovery interval lower limit
- `duration_off`: Recovery interval duration
- `repeats`: Number of intervals

### Cooldown Phase
- `duration_cooldown`: Time in seconds
- `target_cooldown_high`: Upper limit
- `target_cooldown_low`: Lower limit

### Additional Endurance
- `duration_add_endurance`: Extra endurance time
- `target_add_endurance_high`: Upper limit
- `target_add_endurance_low`: Lower limit

## Zwift Integration

Both endpoints return `zwift_zip`: a base64-encoded ZIP file containing .zwo workout files.

### Decoding Zwift Files

```python
import base64
import zipfile
import io

def extract_zwift_workout(zwift_zip_base64):
    # Decode base64
    zip_bytes = base64.b64decode(zwift_zip_base64)
    
    # Extract ZIP
    with zipfile.ZipFile(io.BytesIO(zip_bytes)) as z:
        for filename in z.namelist():
            if filename.endswith('.zwo'):
                content = z.read(filename)
                # Process .zwo XML content
                return content
```

### JavaScript Example

```javascript
function decodeZwiftWorkout(zwiftZipBase64) {
  // Decode base64
  const binaryString = atob(zwiftZipBase64);
  const bytes = new Uint8Array(binaryString.length);
  for (let i = 0; i < binaryString.length; i++) {
    bytes[i] = binaryString.charCodeAt(i);
  }
  
  // Use JSZip or similar library to extract
  // ... 
}
```

## Common Prompt Examples

### Cycling Workouts

- "Easy endurance ride for 90 minutes"
- "Sweet spot intervals, 3x20 minutes"
- "VO2max workout with 5 minute intervals"
- "Progressive tempo ride building every 10 minutes"
- "Threshold over-unders, 4x8 minutes"

### Running Workouts

- "Easy recovery run for 45 minutes"
- "Tempo run with 20 minute main set"
- "Track workout: 6x800m at 5k pace"
- "Fartlek run with varied intensities"
- "Progressive long run finishing at marathon pace"

## Calculating Training Zones

If you don't have user zones, calculate estimates:

### Cycling (FTP-based)
```python
def calculate_cycling_zones(ftp):
    return {
        "Endurance": ftp * 0.75,
        "Tempo": ftp * 0.85,
        "Threshold": ftp * 1.0,
        "VO2Max": ftp * 1.20,
        "Anaerobic": ftp * 1.35
    }
```

### Running (Threshold Pace)
```python
def calculate_running_zones(threshold_pace_ms):
    return {
        "Endurance": threshold_pace_ms * 0.85,
        "Tempo": threshold_pace_ms * 0.92,
        "Threshold": threshold_pace_ms * 1.0,
        "VO2Max": threshold_pace_ms * 1.08,
        "Anaerobic": threshold_pace_ms * 1.15
    }
```

## Error Handling

### Common Errors

```json
{
  "error": "Invalid zones",
  "detail": "Zones must be in ascending order"
}
```

```json
{
  "error": "Missing parameter",
  "detail": "Either ess or intensity_time must be specified"
}
```

```json
{
  "error": "GPT generation failed",
  "detail": "Could not interpret workout request"
}
```

## Best Practices

1. **Validate zones**: Ensure zones are in ascending order
2. **Reasonable limits**: Keep workouts under 6 hours total
3. **Cache responses**: Workouts can be reused for similar requests
4. **Provide context**: More detailed prompts yield better GPT results
5. **Test edge cases**: Very short/long workouts, extreme intensities
6. **Handle timeouts**: GPT generation may take 5-10 seconds

## Integration Examples

### React Hook

```jsx
function useWorkoutGenerator() {
  const [loading, setLoading] = useState(false);
  
  const generateEssWorkout = async (params) => {
    setLoading(true);
    try {
      const response = await fetch('/api/ess_workout/', {
        method: 'POST',
        headers: {
          'PARTNER-ID': partnerId,
          'Authorization': `Bearer ${apiKey}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(params)
      });
      
      const workout = await response.json();
      return workout;
    } finally {
      setLoading(false);
    }
  };
  
  const generateGptWorkout = async (prompt, zones, actType = 'Ride') => {
    setLoading(true);
    try {
      const response = await fetch('/api/gpt_workout/', {
        method: 'POST',
        headers: {
          'PARTNER-ID': partnerId,
          'Authorization': `Bearer ${apiKey}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          user_id: null,
          act_type: actType,
          units: 'Metric',
          zones: zones,
          text_array: [prompt],
          gptw_pk_history: null
        })
      });
      
      const workout = await response.json();
      return workout;
    } finally {
      setLoading(false);
    }
  };
  
  return { generateEssWorkout, generateGptWorkout, loading };
}
```