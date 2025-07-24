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
    "Temperature shows strong daily seasonality with peak at 2:30 PM",
    "Strong negative correlation between temperature and humidity",
    "2 high-severity anomalies detected requiring investigation"
  ],
  "computed_at": "2024-07-23T17:00:00Z"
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
    "alert_threshold": 0.8,
    "min_anomaly_duration": "5m"
  }
}
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "detector_id": "ad_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "status": "active",
  "model_performance": {
    "training_samples": 43200,
    "validation_accuracy": 0.94,
    "precision": 0.89,
    "recall": 0.91,
    "f1_score": 0.90,
    "false_positive_rate": 0.05
  },
  "recent_detections": [
    {
      "detection_id": "det_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
      "timestamp": "2024-07-23T16:30:00Z",
      "anomaly_score": 0.87,
      "severity": "high",
      "affected_features": {
        "temperature": {"score": 0.92, "deviation": "+3.2σ"},
        "pressure": {"score": 0.78, "deviation": "+2.8σ"}
      },
      "description": "Temperature and pressure values significantly outside normal operational range",
      "recommended_actions": [
        "Check sensor calibration",
        "Inspect equipment for overheating",
        "Verify environmental conditions"
      ]
    }
  ],
  "real_time_config": {
    "enabled": true,
    "processing_latency_ms": 150,
    "throughput": "1000 points/second"
  },
  "next_retrain": "2024-07-30T17:00:00Z"
}
</code></pre>
<hr>
<h3>Predictive Maintenance</h3>
<p>Implement predictive maintenance using machine learning models.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-predictive-maintenance
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "maintenance_config": {
    "equipment_type": "industrial_pump",
    "model_type": "random_forest",
    "features": [
      "temperature", "vibration", "pressure", 
      "operating_hours", "power_consumption"
    ],
    "target_failures": [
      "bearing_failure", "seal_degradation", 
      "motor_overheating", "impeller_wear"
    ]
  },
  "training_data": {
    "historical_period": "180d",
    "failure_events": [
      {
        "timestamp": "2024-05-15T10:30:00Z",
        "failure_type": "bearing_failure",
        "downtime_hours": 8,
        "repair_cost": 2500,
        "leading_indicators": [
          {"feature": "vibration", "threshold_exceeded": "7d_before"},
          {"feature": "temperature", "anomaly_detected": "3d_before"}
        ]
      }
    ]
  },
  "prediction_config": {
    "horizon": "30d",
    "confidence_level": 0.9,
    "alert_thresholds": {
      "low_risk": 0.3,
      "medium_risk": 0.6,
      "high_risk": 0.8,
      "critical_risk": 0.95
    }
  }
}
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "model_id": "pm_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "model_performance": {
    "accuracy": 0.89,
    "precision": 0.85,
    "recall": 0.92,
    "f1_score": 0.88,
    "feature_importance": {
      "operating_hours": 0.35,
      "vibration": 0.28,
      "temperature": 0.22,
      "pressure": 0.10,
      "power_consumption": 0.05
    }
  },
  "current_prediction": {
    "overall_risk_score": 0.23,
    "risk_level": "low",
    "failure_probabilities": {
      "bearing_failure": 0.18,
      "seal_degradation": 0.12,
      "motor_overheating": 0.08,
      "impeller_wear": 0.15
    },
    "estimated_time_to_failure": {
      "most_likely": "45d",
      "confidence_interval": ["35d", "60d"]
    }
  },
  "recommendations": {
    "immediate_actions": [],
    "near_term_actions": [
      {
        "action": "schedule_inspection",
        "timeline": "within_30d",
        "priority": "medium",
        "estimated_cost": 200
      }
    ],
    "maintenance_optimization": {
      "suggested_interval": "60d",
      "cost_savings_annual": 3500,
      "downtime_reduction": "40%"
    }
  }
}
</code></pre>
<hr>
<h3>Time-Series Forecasting</h3>
<p>Generate forecasts based on historical telemetry data.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-forecast
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>