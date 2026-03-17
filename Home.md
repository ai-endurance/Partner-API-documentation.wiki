# AI Endurance Partner API Documentation

Welcome to the AI Endurance Partner API documentation. This API enables partners to integrate with AI Endurance's training plan generation and athlete management system.

## Overview

The AI Endurance Partner API provides comprehensive access to:
- User management and athlete profiles
- Training plan generation based on ML models
- Activity data processing and analysis
- Recovery metrics and predictions
- Adaptive training plan adjustments
- Workout generation tools

## Quick Links

- [Getting Started](Getting-Started) - Account setup, authentication, and first API calls
- [API Endpoints](API-Endpoints) - Complete list of available endpoints
- [Training Plan Creation](Training-Plan-Creation) - Required and optional parameters for plan generation
- [Webhooks & Events](Webhooks-and-Events) - Event-driven notifications from AI Endurance
- [User Notifications](User-Notifications) - Handling adaptive training notifications
- [Workout Generators](Workout-Generators) - Dynamic workout creation tools
- [Prediction Templates](Prediction-Templates) - Sport-specific optimization templates

## API Base URL

All API endpoints use the base URL:
```
https://aiendurance.xyz/api/
```

## Authentication

All API calls require authentication via HTTP headers:

```json
{
  "PARTNER-ID": "<partner_id>",
  "Authorization": "Bearer <auth_key>"
}
```

## ReDoc Documentation Access

For interactive API documentation:

1. Create an account at [https://aiendurance.com](https://aiendurance.com)
2. Request access via email to markus@aiendurance.com (include your AI Endurance account email)
3. Once granted, access documentation at [https://aiendurance.xyz/admin/](https://aiendurance.xyz/admin/)

## Support

For API support and questions, contact markus@aiendurance.com

## Version

Current API Version: **v1.40.1788**