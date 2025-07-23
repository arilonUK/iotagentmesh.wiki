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


<h4>Request Example</h4>
<pre><code class="language-http">GET /functions/v1/telemetry-aggregate?agent_id=agent_123&amp;field=temperature&amp;aggregation=avg&amp;interval=1h&amp;start_time=2024-07-23T00:00:00Z&amp;end_time=2024-07-23T23:59:59Z&amp;fill_gaps=true
</code></pre>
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
    },
    {
      "timestamp": "2024-07-23T02:00:00Z",
      "value": 21.8,
      "count": 58,
      "confidence": 0.95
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
<h3>Multi-Field Aggregation</h3>
<p>Aggregate multiple fields simultaneously for efficient processing.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-multi-aggregate
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "fields": [
    {
      "field": "temperature",
      "aggregations": ["avg", "min", "max", "stddev"]
    },
    {
      "field": "humidity", 
      "aggregations": ["avg", "percentile_95"]
    },
    {
      "field": "battery_level",
      "aggregations": ["min", "avg"]
    }
  ],
  "interval": "15m",
  "start_time": "2024-07-23T12:00:00Z",
  "end_time": "2024-07-23T18:00:00Z",
  "options": {
    "fill_gaps": true,
    "interpolation_method": "linear",
    "outlier_detection": true,
    "confidence_intervals": true
  }
}
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "multi_aggregation_id": "magg_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "interval": "15m",
  "data": [
    {
      "timestamp": "2024-07-23T12:00:00Z",
      "temperature": {
        "avg": 23.5,
        "min": 22.8,
        "max": 24.2,
        "stddev": 0.35,
        "confidence_interval": [23.2, 23.8]
      },
      "humidity": {
        "avg": 65.2,
        "percentile_95": 68.1
      },
      "battery_level": {
        "min": 87,
        "avg": 87.5
      },
      "sample_count": 15,
      "data_quality": 0.98
    },
    {
      "timestamp": "2024-07-23T12:15:00Z",
      "temperature": {
        "avg": 23.8,
        "min": 23.1,
        "max": 24.5,
        "stddev": 0.42,
        "confidence_interval": [23.5, 24.1]
      },
      "humidity": {
        "avg": 64.9,
        "percentile_95": 67.8
      },
      "battery_level": {
        "min": 87,
        "avg": 87.3
      },
      "sample_count": 15,
      "data_quality": 1.0
    }
  ],
  "outliers_detected": 2,
  "interpolated_points": 1,
  "computation_time_ms": 678
}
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
        "kurtosis": 2.98,
        "range": 11.6,
        "iqr": 3.4
      },
      "percentiles": {
        "p1": 18.2, "p5": 19.1, "p10": 20.1, "p25": 21.8,
        "p50": 23.5, "p75": 25.2, "p90": 26.8, "p95": 27.9, "p99": 29.5
      },
      "distribution": {
        "type": "normal",
        "parameters": {"mu": 23.47, "sigma": 2.34},
        "goodness_of_fit": 0.94,
        "normality_test": {"statistic": 0.023, "p_value": 0.12}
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
        },
        "weekly_pattern": {
          "detected": false,
          "strength": 0.12
        }
      },
      "anomalies": {
        "count": 23,
        "percentage": 0.05,
        "severity_distribution": {"low": 15, "medium": 6, "high": 2},
        "temporal_distribution": {
          "morning": 8, "afternoon": 12, "evening": 2, "night": 1
        }
      }
    }
  },
  "correlations": {
    "temperature_humidity": {
      "pearson": -0.72,
      "spearman": -0.68,
      "kendall": -0.51,
      "significance": 0.001,
      "interpretation": "strong negative correlation"
    },
    "temperature_pressure": {
      "pearson": 0.31,
      "spearman": 0.29,
      "significance": 0.05,
      "interpretation": "weak positive correlation"
    }
  },
  "time_series_analysis": [
    {
      "date": "2024-07-01",
      "temperature": {
        "mean": 22.1, "stddev": 1.8, "count": 1440,
        "trend_component": 22.0, "seasonal_component": 0.1
      }
    }
  ],
  "insights": [
    "Temperature shows strong daily seasonality with peak at 2:30 PM",
    "Strong negative correlation between temperature and humidity",
    "Gradual warming trend observed over the analysis period",
    "2 high-severity anomalies detected requiring investigation"
  ],
  "computed_at": "2024-07-23T17:00:00Z",
  "computation_time_ms": 2340
}
</code></pre>
<hr>
<h2>Machine Learning Integration</h2>
<h3>Anomaly Detection</h3>
<p>Advanced anomaly detection using multiple algorithms.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-anomaly-detection
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "detection_config": {
    "method": "ensemble",
    "algorithms": [
      {
        "type": "isolation_forest",
        "parameters": {
          "contamination": 0.1,
          "n_estimators": 100,
          "max_samples": "auto"
        },
        "weight": 0.4
      },
      {
        "type": "one_class_svm",
        "parameters": {
          "nu": 0.05,
          "kernel": "rbf",
          "gamma": "scale"
        },
        "weight": 0.3
      },
      {
        "type": "statistical_outlier",
        "parameters": {
          "method": "modified_z_score",
          "threshold": 3.5,
          "window_size": 100
        },
        "weight": 0.3
      }
    ]
  },
  "features": ["temperature", "humidity", "pressure", "battery_level"],
  "training_config": {
    "training_period": "30d",
    "validation_split": 0.2,
    "auto_retrain": true,
    "retrain_interval": "7d"
  },
  "detection_settings": {
    "sensitivity": "medium",
    "real_time": true,
    "batch_size": 100,
    "alert_
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>