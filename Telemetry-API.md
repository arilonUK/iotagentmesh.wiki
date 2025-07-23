# Telemetry API

The Telemetry API provides comprehensive management of time-series data from IoT devices. This includes data ingestion, querying, aggregation, and real-time streaming capabilities.

## Overview

The Telemetry system handles:
- High-volume data ingestion from IoT agents
- Time-series data storage and indexing
- Real-time data streaming and subscriptions
- Flexible querying and aggregation
- Data retention and archival policies
- Integration with alerting and analytics systems

## Base Endpoint
```
/rest/v1/telemetry
```

## Authentication
All endpoints require JWT authentication with appropriate organization access permissions.

**Required Headers:**
```http
Authorization: Bearer YOUR_JWT_TOKEN
apikey: YOUR_SUPABASE_ANON_KEY
Content-Type: application/json
```

---

## Data Ingestion

### Single Data Point Ingestion

Submit a single telemetry data point from an IoT agent.

```http
POST /rest/v1/telemetry
```

#### Request Body

```json
{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "timestamp": "2024-07-23T16:45:00Z",
  "data": {
    "temperature": 23.5,
    "humidity": 65.2,
    "pressure": 1013.25,
    "battery_level": 87,
    "signal_strength": -65
  },
  "metadata": {
    "firmware_version": "1.4.2",
    "sensor_status": "normal",
    "calibration_applied": true
  }
}