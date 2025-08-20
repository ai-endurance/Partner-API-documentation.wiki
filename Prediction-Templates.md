# Prediction Templates

Prediction templates define which physiological systems to optimize for different event types. These templates are submitted to the `/prediction_partner/` endpoint when creating training plans.

## Overview

Each prediction consists of:
- **Discipline**: The physiological system to train
- **Weight**: Relative importance (0.0 to 1.0)

Multiple disciplines can be combined, with weights determining the training emphasis.

## Discipline Types

### Cycling Disciplines
- `Ultra Endurance Power` - Long steady efforts
- `Endurance Power Cycling` - Aerobic endurance
- `Critical Cycling Power` - Sustained high power
- `FTP` - Functional Threshold Power
- `VO2Max` - Maximum aerobic power

### Running Disciplines (Power-based)
- `Ultra Endurance Power` - Ultra-distance efforts
- `Endurance Power Running` - Marathon/half-marathon
- `Critical Running Power` - 5k-10k performance

### Running Disciplines (Pace-based)
- `Ultra Endurance Pace` - Ultra-distance pace
- `Endurance Pace` - Marathon pace
- `10k Pace` - 10k race pace
- `5k Pace` - 5k race pace

### Swimming Disciplines
- `Critical Swim Speed` - CSS for pool swimming

## Cyclist Templates

### Road Events

```json
// Gran Fondo
[
  { "discipline": "Ultra Endurance Power", "weight": 0.8 },
  { "discipline": "Critical Cycling Power", "weight": 0.2 }
]

// Hilly Gran Fondo
[
  { "discipline": "Ultra Endurance Power", "weight": 0.7 },
  { "discipline": "Critical Cycling Power", "weight": 0.3 }
]

// Century Ride
[
  { "discipline": "Ultra Endurance Power", "weight": 0.9 },
  { "discipline": "FTP", "weight": 0.1 }
]

// Criterium
[
  { "discipline": "FTP", "weight": 0.5 },
  { "discipline": "VO2Max", "weight": 0.5 }
]

// Time Trial
[
  { "discipline": "FTP", "weight": 1.0 }
]

// Stage Race
[
  { "discipline": "FTP", "weight": 0.6 },
  { "discipline": "Ultra Endurance Power", "weight": 0.3 },
  { "discipline": "VO2Max", "weight": 0.1 }
]
```

## Runner Templates

### Using Running Power

```json
// 5k/10k
[
  { "discipline": "Critical Running Power", "weight": 1.0 }
]

// Half-Marathon
[
  { "discipline": "Ultra Endurance Power", "weight": 0.7 },
  { "discipline": "Critical Running Power", "weight": 0.3 }
]

// Marathon
[
  { "discipline": "Ultra Endurance Power", "weight": 0.8 },
  { "discipline": "Critical Running Power", "weight": 0.2 }
]

// Ultra Marathon
[
  { "discipline": "Ultra Endurance Power", "weight": 1.0 }
]

// Hilly Ultra
[
  { "discipline": "Ultra Endurance Power", "weight": 0.8 },
  { "discipline": "Critical Running Power", "weight": 0.2 }
]

// Trail Marathon
[
  { "discipline": "Ultra Endurance Power", "weight": 0.7 },
  { "discipline": "Critical Running Power", "weight": 0.3 }
]
```

### Using Running Pace (No Power Meter)

```json
// 5k
[
  { "discipline": "5k Pace", "weight": 1.0 }
]

// 10k
[
  { "discipline": "10k Pace", "weight": 1.0 }
]

// Half-Marathon
[
  { "discipline": "Endurance Pace", "weight": 0.7 },
  { "discipline": "10k Pace", "weight": 0.3 }
]

// Marathon
[
  { "discipline": "Endurance Pace", "weight": 0.8 },
  { "discipline": "10k Pace", "weight": 0.2 }
]

// Ultra Marathon
[
  { "discipline": "Ultra Endurance Pace", "weight": 1.0 }
]

// Hilly Ultra
[
  { "discipline": "Ultra Endurance Pace", "weight": 0.8 },
  { "discipline": "10k Pace", "weight": 0.2 }
]
```

## Triathlete Templates

### Using Running Power

```json
// Sprint Distance (Not Hilly)
[
  { "discipline": "FTP", "weight": 1.0 },
  { "discipline": "Critical Running Power", "weight": 1.0 }
]

// Olympic Distance (Not Hilly)
[
  { "discipline": "FTP", "weight": 0.9 },
  { "discipline": "Endurance Power Cycling", "weight": 0.1 },
  { "discipline": "Critical Running Power", "weight": 0.9 },
  { "discipline": "Endurance Power Running", "weight": 0.1 }
]

// Half-Ironman (Not Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 0.8 },
  { "discipline": "FTP", "weight": 0.2 },
  { "discipline": "Endurance Power Running", "weight": 0.8 },
  { "discipline": "Critical Running Power", "weight": 0.2 }
]

// Ironman (Not Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 1.0 },
  { "discipline": "Endurance Power Running", "weight": 1.0 }
]

// Sprint Distance (Hilly)
[
  { "discipline": "FTP", "weight": 1.0 },
  { "discipline": "Critical Running Power", "weight": 1.0 }
]

// Olympic Distance (Hilly)
[
  { "discipline": "FTP", "weight": 1.0 },
  { "discipline": "Critical Running Power", "weight": 1.0 }
]

// Half-Ironman (Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 0.7 },
  { "discipline": "FTP", "weight": 0.3 },
  { "discipline": "Endurance Power Running", "weight": 0.7 },
  { "discipline": "Critical Running Power", "weight": 0.3 }
]

// Ironman (Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 0.8 },
  { "discipline": "FTP", "weight": 0.2 },
  { "discipline": "Endurance Power Running", "weight": 0.8 },
  { "discipline": "Critical Running Power", "weight": 0.2 }
]
```

### Using Running Pace (No Power Meter)

```json
// Sprint Distance (Not Hilly)
[
  { "discipline": "FTP", "weight": 1.0 },
  { "discipline": "5k Pace", "weight": 1.0 }
]

// Olympic Distance (Not Hilly)
[
  { "discipline": "FTP", "weight": 0.9 },
  { "discipline": "Endurance Power Cycling", "weight": 0.1 },
  { "discipline": "10k Pace", "weight": 1.0 }
]

// Half-Ironman (Not Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 0.8 },
  { "discipline": "FTP", "weight": 0.2 },
  { "discipline": "Endurance Pace", "weight": 0.8 },
  { "discipline": "10k Pace", "weight": 0.2 }
]

// Ironman (Not Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 1.0 },
  { "discipline": "Endurance Pace", "weight": 1.0 }
]

// Sprint Distance (Hilly)
[
  { "discipline": "FTP", "weight": 1.0 },
  { "discipline": "5k Pace", "weight": 1.0 }
]

// Olympic Distance (Hilly)
[
  { "discipline": "FTP", "weight": 1.0 },
  { "discipline": "10k Pace", "weight": 1.0 }
]

// Half-Ironman (Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 0.7 },
  { "discipline": "FTP", "weight": 0.3 },
  { "discipline": "Endurance Pace", "weight": 0.7 },
  { "discipline": "10k Pace", "weight": 0.3 }
]

// Ironman (Hilly)
[
  { "discipline": "Endurance Power Cycling", "weight": 0.8 },
  { "discipline": "FTP", "weight": 0.2 },
  { "discipline": "Endurance Pace", "weight": 0.8 },
  { "discipline": "10k Pace", "weight": 0.2 }
]
```

## Implementation Example

### Setting Predictions for a Marathon Runner

```python
def create_marathon_predictions(user_id, goal_event_id, uses_power=False):
    """
    Create prediction entries for a marathon runner
    """
    api = APIClient()
    
    if uses_power:
        predictions = [
            { "discipline": "Ultra Endurance Power", "weight": 0.8 },
            { "discipline": "Critical Running Power", "weight": 0.2 }
        ]
    else:
        predictions = [
            { "discipline": "Endurance Pace", "weight": 0.8 },
            { "discipline": "10k Pace", "weight": 0.2 }
        ]
    
    # Submit each prediction
    for pred in predictions:
        response = api.post('/prediction_partner/', {
            "discipline": pred["discipline"],
            "weight": pred["weight"],
            "user": user_id,
            "goal_event": goal_event_id
        })
        print(f"Created prediction: {pred['discipline']}")
    
    return predictions
```

### JavaScript Implementation

```javascript
async function setTriathlonPredictions(userId, goalEventId, distance, isHilly) {
  const predictions = getTriathlonTemplate(distance, isHilly);
  
  for (const pred of predictions) {
    await fetch('/api/prediction_partner/', {
      method: 'POST',
      headers: {
        'PARTNER-ID': partnerId,
        'Authorization': `Bearer ${apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        discipline: pred.discipline,
        weight: pred.weight,
        user: userId,
        goal_event: goalEventId
      })
    });
  }
}

function getTriathlonTemplate(distance, isHilly) {
  const templates = {
    'sprint': {
      flat: [
        { discipline: 'FTP', weight: 1.0 },
        { discipline: 'Critical Running Power', weight: 1.0 }
      ],
      hilly: [
        { discipline: 'FTP', weight: 1.0 },
        { discipline: 'Critical Running Power', weight: 1.0 }
      ]
    },
    'olympic': {
      flat: [
        { discipline: 'FTP', weight: 0.9 },
        { discipline: 'Endurance Power Cycling', weight: 0.1 },
        { discipline: 'Critical Running Power', weight: 0.9 },
        { discipline: 'Endurance Power Running', weight: 0.1 }
      ],
      hilly: [
        { discipline: 'FTP', weight: 1.0 },
        { discipline: 'Critical Running Power', weight: 1.0 }
      ]
    }
    // ... add other distances
  };
  
  const terrain = isHilly ? 'hilly' : 'flat';
  return templates[distance][terrain];
}
```

## Custom Templates

You can create custom templates for specific events:

### Mountain Running
```json
[
  { "discipline": "Critical Running Power", "weight": 0.4 },
  { "discipline": "Ultra Endurance Power", "weight": 0.6 }
]
```

### Gravel Racing
```json
[
  { "discipline": "Ultra Endurance Power", "weight": 0.6 },
  { "discipline": "FTP", "weight": 0.3 },
  { "discipline": "VO2Max", "weight": 0.1 }
]
```

### Obstacle Course Racing
```json
[
  { "discipline": "Critical Running Power", "weight": 0.6 },
  { "discipline": "Endurance Power Running", "weight": 0.4 }
]
```

## Weight Guidelines

- **1.0**: Single focus discipline
- **0.8-0.9**: Primary discipline
- **0.5-0.7**: Important secondary discipline
- **0.2-0.4**: Supporting discipline
- **0.1-0.2**: Minor emphasis

## Best Practices

1. **Total weights don't need to sum to 1.0** - They represent relative importance
2. **Match terrain profile** - Use "hilly" variants for courses with >500m elevation per 50km
3. **Consider athlete strengths** - Adjust weights based on individual limiters
4. **Update for race phases** - Modify weights as race approaches
5. **Validate discipline names** - Use exact strings from the templates

## Common Mistakes to Avoid

- ❌ Using pace disciplines when user has power meter
- ❌ Missing swimming predictions for triathletes
- ❌ Using road templates for trail events
- ❌ Setting all weights to 1.0 (loses relative importance)
- ❌ Forgetting to create predictions for both bike and run in triathlon