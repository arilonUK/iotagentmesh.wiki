<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Telemetry API</h1>
<p>The Telemetry API provides comprehensive management of time-series data from IoT devices, including high-volume data ingestion, real-time processing, advanced analytics, and machine learning integration within the IoT Agent Mesh platform.</p>
<h2>Overview</h2>
<p>The Telemetry system is designed for enterprise-scale IoT deployments and provides:</p>
<ul>
<li><strong>High-Volume Data Ingestion</strong>: Process millions of data points per day with batch optimization</li>
<li><strong>Real-Time Data Streaming</strong>: WebSocket subscriptions with sub-second latency</li>
<li><strong>Advanced Analytics</strong>: Statistical analysis, forecasting, and anomaly detection</li>
<li><strong>Machine Learning Integration</strong>: Predictive maintenance and intelligent monitoring</li>
<li><strong>Flexible Schema Management</strong>: Dynamic data validation and transformation</li>
<li><strong>Enterprise Features</strong>: Multi-region deployment, compliance tools, and audit logging</li>
<li><strong>Data Lifecycle Management</strong>: Automated archival, compression, and retention policies</li>
</ul>
<h2>Base Endpoint</h2>
<pre><code>/rest/v1/telemetry
/functions/v1/telemetry-*
</code></pre>
<h2>Authentication</h2>
<p>All endpoints require JWT authentication with appropriate organization access permissions.</p>
<p><strong>Required Headers:</strong></p>
<pre><code class="language-http">Authorization: Bearer YOUR_JWT_TOKEN
apikey: YOUR_SUPABASE_ANON_KEY
Content-Type: application/json
</code></pre>
<hr>
<h2>Data Ingestion</h2>
<h3>Single Data Point Ingestion</h3>
<p>Submit a single telemetry data point from an IoT agent.</p>
<pre><code class="language-http">POST /rest/v1/telemetry
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "timestamp": "2024-07-23T16:45:00Z",
  "data": {
    "temperature": 23.5,
    "humidity": 65.2,
    "pressure": 1013.25,
    "battery_level": 87,
    "signal_strength": -65,
    "location": {
      "lat": 40.7128,
      "lon": -74.0060
    },
    "status": "normal"
  },
  "metadata": {
    "firmware_version": "1.4.2",
    "sensor_status": "calibrated",
    "collection_method": "automatic",
    "quality_score": 0.98
  }
}
</code></pre>
<h4>Request Schema</h4>

Field | Type | Required | Description
-- | -- | -- | --
agent_id | string | Yes | Unique identifier of the reporting agent
timestamp | string | No | ISO 8601 timestamp (defaults to current time)
data | object | Yes | Telemetry data payload (flexible schema)
metadata | object | No | Additional context and diagnostic information


<h4>Response</h4>
<pre><code class="language-json">{
  "aggregation_id": "agg_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "field": "temperature",
  "aggregation": "avg",
  "interval": "1h",
  "timezone": "UTC",
  "data": [
    {
      "timestamp": "2024-07-23T00:00:00Z",
      "value": 22.3,
      "count": 60,
      "confidence": 0.98
    },
    {
      "timestamp": "2024-07-23T01:00:00Z",
      "value": 22.1,
      "count": 60,
      "confidence": 0.97
    }
  ],
  "summary": {
    "total_points": 1440,
    "intervals": 24,
    "min_value": 21.2,
    "max_value": 25.8,
    "avg_value": 23.1,
    "data_completeness": 0.97
  },
  "computation_time_ms": 450,
  "cache_hit": false
}
</code></pre>
<h4>Code Examples</h4>
<p><strong>JavaScript/TypeScript:</strong></p>
<pre><code class="language-javascript">const response = await supabase.functions.invoke('telemetry-aggregate', {
  body: {
    agent_id: 'agent_01H8K2M3N4P5Q6R7S8T9U0V1W2',
    field: 'temperature',
    aggregation: 'avg',
    interval: '1h',
    start_time: '2024-07-23T00:00:00Z',
    end_time: '2024-07-23T23:59:59Z',
    fill_gaps: true,
    timezone: 'America/New_York'
  }
})

console.log('Aggregated data:', response.data.data)
</code></pre>
<hr>
<h3>Statistical Analysis</h3>
<p>Perform comprehensive statistical analysis on telemetry data.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-statistics
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_ids": ["agent_01H8K2M3N4P5Q6R7S8T9U0V1W2"],
  "fields": ["temperature", "humidity", "pressure"],
  "time_range": {
    "start": "2024-07-01T00:00:00Z",
    "end": "2024-07-31T23:59:59Z"
  },
  "statistics": [
    "descriptive", "distribution", "correlation", 
    "trend_analysis", "seasonality", "anomaly_detection"
  ],
  "grouping": {
    "time_interval": "1d",
    "group_by": ["agent_id", "location"]
  },
  "advanced_options": {
    "confidence_level": 0.95,
    "outlier_method": "iqr",
    "seasonality_periods": [24, 168, 720]
  }
}
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "analysis_id": "stats_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "time_range": "30 days",
  "results": {
    "temperature": {
      "descriptive": {
        "count": 44640,
        "mean": 23.47,
        "median": 23.5,
        "mode": 23.0,
        "stddev": 2.34,
        "variance": 5.48,
        "skewness": -0.12,
        "kurtosis": 2.98
      },
      "distribution": {
        "type": "normal",
        "parameters": {"mu": 23.47, "sigma": 2.34},
        "goodness_of_fit": 0.94
      },
      "trend_analysis": {
        "trend": "increasing",
        "slope": 0.025,
        "r_squared": 0.15,
        "significance": 0.001
      },
      "seasonality": {
        "daily_pattern": {
          "detected": true,
          "amplitude": 3.2,
          "phase_offset_hours": 14.5,
          "strength": 0.78
        }
      },
      "anomalies": {
        "count": 23,
        "percentage": 0.05,
        "severity_distribution": {"low": 15, "medium": 6, "high": 2}
      }
    }
  },
  "correlations": {
    "temperature_humidity": {
      "pearson": -0.72,
      "spearman": -0.68,
      "significance": 0.001,
      "interpretation": "strong negative correlation"
    }
  },
  "insights": [
    "Temperature shows strong daily seasonality with peak at
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>