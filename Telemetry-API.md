<html>
<body>
<!--StartFragment--><html><head></head><body><p>// Check cache first
if (use_cache &amp;&amp; !aggregation) {
const cacheKey = this.generateCacheKey(params)
const cached = this.cache.get(cacheKey)</p>
<pre><code>  if (cached) {
    return cached
  }
}

let query = this.supabase
  .from('telemetry')
  .select(fields.join(','))

// Apply filters
if (agent_id) {
  query = query.eq('agent_id', agent_id)
}

if (time_range) {
  query = query
    .gte('timestamp', time_range.start)
    .lte('timestamp', time_range.end)
}

// Apply additional filters
Object.entries(filters).forEach(([field, condition]) =&gt; {
  if (condition.eq) query = query.eq(field, condition.eq)
  if (condition.gt) query = query.gt(field, condition.gt)
  if (condition.lt) query = query.lt(field, condition.lt)
  if (condition.gte) query = query.gte(field, condition.gte)
  if (condition.lte) query = query.lte(field, condition.lte)
})

query = query
  .order('timestamp', { ascending: false })
  .limit(limit)

const { data, error } = await query

if (error) throw error

// Cache results
if (use_cache) {
  const cacheKey = this.generateCacheKey(params)
  this.cache.set(cacheKey, data)
}

return data
</code></pre>
<p>}</p>
<p>// Batch processing setup
setupBatchProcessing() {
// Process batch every N seconds or when batch size reached
setInterval(() =&gt; {
if (this.batchQueue.length &gt; 0) {
this.processBatch()
}
}, this.batchTimeout)
}</p>
<p>async processBatch() {
if (this.batchQueue.length === 0) return</p>
<pre><code>const batch = this.batchQueue.splice(0, this.batchSize)

try {
  const { data, error } = await this.supabase
    .from('telemetry')
    .insert(batch)
    .select()
  
  if (error) {
    console.error('Batch insert failed:', error)
    // Re-queue failed items for retry
    this.batchQueue.unshift(...batch)
  } else {
    console.log(`Successfully ingested batch of ${batch.length} telemetry points`)
  }
} catch (error) {
  console.error('Batch processing error:', error)
  // Re-queue for retry
  this.batchQueue.unshift(...batch)
}
</code></pre>
<p>}</p>
<p>// Utility methods
generateCacheKey(params) {
return JSON.stringify(params)
}</p>
<p>matchesFilter(data, filter) {
return Object.entries(filter).every(([field, condition]) =&gt; {
const value = field.includes('-&gt;') ?
this.getNestedValue(data, field) : data[field]</p>
<pre><code>  if (condition.eq &amp;&amp; value !== condition.eq) return false
  if (condition.gt &amp;&amp; value &lt;= condition.gt) return false
  if (condition.lt &amp;&amp; value &gt;= condition.lt) return false
  if (condition.gte &amp;&amp; value &lt; condition.gte) return false
  if (condition.lte &amp;&amp; value &gt; condition.lte) return false
  
  return true
})
</code></pre>
<p>}</p>
<p>getNestedValue(obj, path) {
return path.split('-&gt;').reduce((current, key) =&gt; {
return current &amp;&amp; current[key.replace(/'/g, '')]
}, obj)
}</p>
<p>// Cleanup
unsubscribeAll() {
this.subscriptions.forEach(channel =&gt; channel.unsubscribe())
this.subscriptions.clear()
}</p>
<p>async cleanup() {
this.unsubscribeAll()</p>
<pre><code>// Process remaining batch items
if (this.batchQueue.length &gt; 0) {
  await this.processBatch()
}
</code></pre>
<p>}
}</p>
<p>// Usage example
const telemetryManager = new TelemetryManager(
'https://your-project.supabase.co',
'your-anon-key'
)</p>
<p>// High-volume batch ingestion
await telemetryManager.ingestTelemetry('agent_123', {
temperature: 23.5,
humidity: 65.2,
timestamp: new Date().toISOString()
}, { batch: true })</p>
<p>// Real-time subscription
telemetryManager.subscribeToAgent('agent_123', (data) =&gt; {
console.log('New telemetry:', data)</p>
<p>// Update dashboard, trigger alerts, etc.
updateDashboard(data)
}, {
filter: { 'data-&gt;&gt;temperature': { gt: 30 } },
transform: (data) =&gt; ({
...data,
temperature_f: data.data.temperature * 9/5 + 32
})
})</p>
<p>// Advanced querying
const recentData = await telemetryManager.queryTelemetry({
agent_id: 'agent_123',
fields: ['timestamp', 'data'],
time_range: {
start: '2024-07-23T00:00:00Z',
end: '2024-07-23T23:59:59Z'
},
filters: {
'data-&gt;&gt;temperature': { gte: 20, lte: 30 },
'data-&gt;&gt;humidity': { gt: 60 }
},
limit: 500,
use_cache: true
})</p>
<pre><code>
---

## Machine Learning Integration

### Predictive Maintenance

Implement predictive maintenance using telemetry data.

```http
POST /functions/v1/telemetry-predictive-maintenance
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "maintenance_type": "predictive",
  "features": [
    "temperature",
    "vibration", 
    "pressure",
    "operating_hours"
  ],
  "training_data": {
    "historical_period": "180d",
    "failure_events": [
      {
        "timestamp": "2024-05-15T10:30:00Z",
        "type": "bearing_failure",
        "leading_indicators": ["increased_vibration", "temperature_spike"]
      }
    ]
  },
  "prediction_horizon": "30d",
  "alert_thresholds": {
    "low_risk": 0.3,
    "medium_risk": 0.6,
    "high_risk": 0.8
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
    "false_positive_rate": 0.12
  },
  "current_prediction": {
    "failure_probability": 0.23,
    "risk_level": "low",
    "estimated_time_to_failure": "45d",
    "confidence_interval": [0.18, 0.28],
    "contributing_factors": [
      {
        "feature": "operating_hours",
        "importance": 0.35,
        "current_value": 8760,
        "threshold": 10000
      },
      {
        "feature": "temperature",
        "importance": 0.28,
        "trend": "increasing",
        "anomaly_score": 0.12
      }
    ]
  },
  "recommendations": [
    "Schedule inspection in 30 days",
    "Monitor temperature trend closely",
    "Check lubrication levels at next maintenance"
  ],
  "next_update": "2024-07-24T17:00:00Z"
}
</code></pre>
<h3>Anomaly Detection</h3>
<p>Advanced anomaly detection using machine learning.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-anomaly-detection
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "detection_method": "ensemble",
  "algorithms": [
    {
      "type": "isolation_forest",
      "parameters": {
        "contamination": 0.1,
        "n_estimators": 100
      }
    },
    {
      "type": "one_class_svm",
      "parameters": {
        "nu": 0.05,
        "kernel": "rbf"
      }
    },
    {
      "type": "statistical",
      "parameters": {
        "method": "z_score",
        "threshold": 3.0
      }
    }
  ],
  "features": ["temperature", "humidity", "pressure", "vibration"],
  "training_period": "30d",
  "sensitivity": "medium",
  "real_time": true
}
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "detector_id": "ad_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "status": "active",
  "model_metrics": {
    "training_samples": 43200,
    "baseline_established": true,
    "false_positive_rate": 0.05,
    "detection_accuracy": 0.94
  },
  "recent_anomalies": [
    {
      "timestamp": "2024-07-23T16:30:00Z",
      "anomaly_score": 0.87,
      "severity": "high",
      "affected_features": ["temperature", "pressure"],
      "description": "Temperature and pressure values significantly outside normal range",
      "suggested_actions": ["Check sensor calibration", "Inspect equipment"]
    }
  ],
  "real_time_monitoring": {
    "enabled": true,
    "detection_latency_ms": 150,
    "processing_rate": "1000 points/second"
  }
}
</code></pre>
<hr>
<h2>Data Lifecycle Management</h2>
<h3>Archival Policies</h3>
<p>Implement automated data archival for long-term storage.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-archival-policy
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "policy_name": "Standard IoT Data Retention",
  "organization_id": "org_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "rules": [
    {
      "data_age": "7d",
      "action": "downsample",
      "target_interval": "1m",
      "storage_tier": "hot"
    },
    {
      "data_age": "30d", 
      "action": "downsample",
      "target_interval": "5m",
      "storage_tier": "warm"
    },
    {
      "data_age": "90d",
      "action": "archive",
      "compression": "gzip",
      "storage_tier": "cold"
    },
    {
      "data_age": "2y",
      "action": "delete",
      "backup_required": true
    }
  ],
  "exceptions": [
    {
      "condition": "severity = 'critical'",
      "retention_period": "5y",
      "storage_tier": "warm"
    },
    {
      "condition": "tags @&gt; ['audit_required']",
      "retention_period": "7y",
      "storage_tier": "compliance"
    }
  ]
}
</code></pre>
<h3>Data Compression</h3>
<p>Optimize storage through intelligent compression.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-compression
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "compression_strategy": "adaptive",
  "methods": [
    {
      "type": "delta_compression",
      "fields": ["timestamp"],
      "precision": "second"
    },
    {
      "type": "quantization",
      "fields": ["temperature"],
      "precision": 0.1,
      "range": [-50, 100]
    },
    {
      "type": "dictionary_compression",
      "fields": ["status", "location"],
      "dictionary_size": 256
    },
    {
      "type": "run_length_encoding",
      "fields": ["mode", "state"],
      "min_run_length": 3
    }
  ],
  "target_compression_ratio": 0.3,
  "preserve_precision": {
    "temperature": 0.1,
    "humidity": 1.0,
    "pressure": 0.01
  }
}
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "compression_id": "comp_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
  "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "results": {
    "original_size_mb": 1024.5,
    "compressed_size_mb": 287.3,
    "compression_ratio": 0.28,
    "space_saved_mb": 737.2,
    "space_saved_percentage": 72.0
  },
  "compression_details": {
    "delta_compression": {
      "timestamp": {"ratio": 0.15, "size_reduction_mb": 124.8}
    },
    "quantization": {
      "temperature": {"ratio": 0.45, "precision_loss": 0.05}
    },
    "dictionary_compression": {
      "status": {"dictionary_size": 12, "ratio": 0.08},
      "location": {"dictionary_size": 45, "ratio": 0.12}
    }
  },
  "quality_metrics": {
    "data_fidelity": 0.98,
    "query_performance_impact": "minimal",
    "decompression_speed": "15ms/MB"
  }
}
</code></pre>
<hr>
<h2>Advanced Monitoring and Observability</h2>
<h3>Performance Monitoring</h3>
<p>Monitor telemetry system performance and health.</p>
<pre><code class="language-http">GET /functions/v1/telemetry-performance-metrics
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "system_health": {
    "overall_status": "healthy",
    "uptime_percentage": 99.97,
    "last_incident": "2024-07-20T10:15:00Z"
  },
  "ingestion_metrics": {
    "current_rate": 15420,
    "peak_rate_24h": 28560,
    "average_rate_24h": 12340,
    "success_rate": 99.95,
    "error_rate": 0.05,
    "latency_metrics": {
      "p50": 12,
      "p95": 45,
      "p99": 120,
      "unit": "milliseconds"
    }
  },
  "storage_metrics": {
    "total_data_points": 15678432190,
    "storage_used_gb": 4567.8,
    "compression_ratio": 0.31,
    "growth_rate_gb_per_day": 45.6
  },
  "query_performance": {
    "average_query_time_ms": 85,
    "cache_hit_rate": 0.78,
    "slow_queries_24h": 23,
    "most_expensive_queries": [
      {
        "query_pattern": "historical_aggregation",
        "avg_execution_time_ms": 1250,
        "frequency": 45
      }
    ]
  },
  "real_time_metrics": {
    "active_subscriptions": 1247,
    "message_rate_per_second": 8560,
    "connection_count": 892,
    "latency_p95_ms": 15
  }
}
</code></pre>
<h3>Alert and Notification Metrics</h3>
<p>Track alert system performance.</p>
<pre><code class="language-http">GET /functions/v1/telemetry-alert-metrics
</code></pre>
<h4>Response</h4>
<pre><code class="language-json">{
  "alert_statistics": {
    "total_alerts_24h": 156,
    "by_severity": {
      "critical": 3,
      "high": 12,
      "medium": 67,
      "low": 74
    },
    "by_type": {
      "threshold_exceeded": 89,
      "anomaly_detected": 34,
      "data_quality": 18,
      "system_health": 15
    }
  },
  "notification_performance": {
    "delivery_success_rate": 0.987,
    "average_delivery_time_seconds": 2.3,
    "failed_notifications": 12,
    "retry_attempts": 28
  },
  "response_metrics": {
    "acknowledgment_rate": 0.94,
    "average_acknowledgment_time_minutes": 8.5,
    "resolution_rate": 0.89,
    "average_resolution_time_minutes": 22.3
  }
}
</code></pre>
<hr>
<h2>Security and Compliance</h2>
<h3>Data Encryption</h3>
<p>Ensure telemetry data is properly encrypted.</p>
<pre><code class="language-http">POST /functions/v1/telemetry-encryption-config
</code></pre>
<h4>Request Body</h4>
<pre><code class="language-json">{
  "organization_id": "org_01H8K2M3N4P5Q6R7S8T9U0V1W2",
  "encryption_settings": {
    "at_rest": {
      "enabled": true,
      "algorithm": "AES-256-GCM",
      "key_rotation_days": 90,
      "key_management": "customer_managed"
    },
    "in_transit": {
      "enabled": true,
      "tls_version": "1.3",
      "cipher_suites": ["TLS_AES_256_GCM_SHA384"],
      "certificate_pinning": true
    },
    "field_level": {
      "enabled": true,
      "encrypted_fields": [
        "location",
        "device_id", 
        "user_data"
      ],
      "encryption_key_per_agent": true
    }
  },
  "compliance_requirements": ["SOC2", "GDPR", "HIPAA"]
}
</code></pre>
<h3>Audit Logging</h3>
<p>Comprehensive audit logging for telemetry operations.</p>
<pre><code class="language-http">GET /functions/v1/telemetry-audit-logs
</code></pre>
<h4>Query Parameters</h4>

Parameter | Description | Example
-- | -- | --
start_date | Start of audit period | 2024-07-20T00:00:00Z
end_date | End of audit period | 2024-07-23T23:59:59Z
event_type | Type of events to filter | data_access, config_change
user_id | Filter by specific user | user_123
agent_id | Filter by specific agent | agent_456


<h4>Response</h4>
<pre><code class="language-json">{
  "audit_logs": [
    {
      "event_id": "audit_01H8K3L4M5N6O7P8Q9R0S1T2U3V4",
      "timestamp": "2024-07-23T16:45:32Z",
      "event_type": "telemetry_access",
      "user_id": "user_01H8K2M3N4P5Q6R7S8T9U0V1W2",
      "user_email": "analyst@company.com",
      "organization_id": "org_01H8K2M3N4P5Q6R7S8T9U0V1W2",
      "resource": {
        "type": "telemetry_query",
        "agent_id": "agent_01H8K2M3N4P5Q6R7S8T9U0V1W2",
        "time_range": "24h",
        "fields_accessed": ["temperature", "humidity"]
      },
      "action": "query_executed",
      "ip_address": "192.168.1.100",
      "user_agent": "Mozilla/5.0...",
      "result": "success",
      "records_returned": 1440
    },
    {
      "event_id": "audit_01H8K3L4M5N6O7P8Q9R0S1T2U3V5",
      "timestamp": "2024-07-23T15:30:15Z", 
      "event_type": "configuration_change",
      "user_id": "user_01H8K2M3N4P5Q6R7S8T9U0V1W2",
      "action": "retention_policy_updated",
      "resource": {
        "type": "archival_policy",
        "policy_id": "policy_123"
      },
      "changes": {
        "retention_period": {
          "old": "90d",
          "new": "180d"
        }
      },
      "justification": "Compliance requirement update"
    }
  ],
  "summary": {
    "total_events": 2847,
    "unique_users": 12,
    "event_types": {
      "telemetry_access": 2145,
      "configuration_change": 78,
      "data_export": 145,
      "alert_configuration": 234
    }
  }
}
</code></pre>
<hr>
<h2>SDK Integration Examples</h2>
<h3>Python SDK Advanced Usage</h3>
<pre><code class="language-python">import asyncio
from datetime import datetime, timedelta
from iotagentmesh import TelemetryClient, TelemetryStream

class AdvancedTelemetryManager:
    def __init__(self, config):
        self.client = TelemetryClient(
            url=config['supabase_url'],
            key=config['supabase_key']
        )
        self.streams = {}
        
    async def setup_predictive_monitoring(self, agent_id):
        """Set up predictive monitoring for an agent"""
        
        # Create anomaly detection model
        anomaly_config = {
            'agent_id': agent_id,
            'features': ['temperature', 'vibration', 'pressure'],
            'algorithms': ['isolation_forest', 'statistical'],
            'real_time': True,
            'sensitivity': 'medium'
        }
        
        detector = await self.client.create_anomaly_detector(anomaly_config)
        
        # Set up real-time stream processing
        stream_config = {
            'name': f'Predictive Monitor {agent_id}',
            'source': {'agent_id': agent_id},
            'processing': {
                'window_size': '5m',
                'triggers': [
                    {
                        'type': 'anomaly_score',
                        'threshold': 0.8,
                        'action': 'alert'
                    }
                ]
            }
        }
        
        stream = await self.client.create_stream(stream_config)
        self.streams[agent_id] = stream
        
        return {
            'detector_id': detector.id,
            'stream_id': stream.id,
            'status': 'active'
        }
    
    async def bulk_historical_analysis(self, agent_ids, start_date, end_date):
        """Perform bulk historical analysis across multiple agents"""
        
        tasks = []
        for agent_id in agent_ids:
            task = self.analyze_agent_history(agent_id, start_date, end_date)
            tasks.append(task)
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # Aggregate results
        summary = {
            'agents_analyzed': len(agent_ids),
            'time_period': f"{start_date} to {end_date}",
            'total_data_points': sum(r.get('data_points', 0) for r in results if isinstance(r, dict)),
            'anomalies_detected': sum(r.get('anomalies', 0) for r in results if isinstance(r, dict)),
            'agent_results': dict(zip(agent_ids, results))
        }
        
        return summary
    
    async def analyze_agent_history(self, agent_id, start_date, end_date):
        """Analyze historical data for a single agent"""
        
        try:
            # Get telemetry data
            telemetry = await self.client.query_telemetry({
                'agent_id': agent_id,
                'time_range': {'start': start_date, 'end': end_date},
                'fields': ['timestamp', 'data'],
                'limit': 10000
            })
            
            # Perform statistical analysis
            stats = await self.client.calculate_statistics({
                'data': telemetry,
                'fields': ['temperature', 'humidity', 'pressure'],
                'statistics': ['mean', 'std', 'percentiles', 'trend']
            })
            
            # Detect patterns
            patterns = await self.client.detect_patterns({
                'data': telemetry,
                'pattern_types': ['seasonal', 'trend', 'anomalies']
            })
            
            return {
                'agent_id': agent_id,
                'data_points': len(telemetry),
                'statistics': stats,
                'patterns': patterns,
                'anomalies': len(patterns.get('anomalies', []))
            }
            
        except Exception as e:
            return {
                'agent_id': agent_id,
                'error': str(e),
                'status': 'failed'
            }
    
    async def optimize_storage(self, organization_id):
        """Optimize storage for an organization"""
        
        # Analyze current storage usage
        usage = await self.client.get_storage_usage(organization_id)
        
        recommendations = []
        
        # Check for compression opportunities
        if usage['compression_ratio'] &gt; 0.5:
            recommendations.append({
                'type': 'compression',
                'potential_savings': usage['total_size'] * 0.3,
                'action': 'Enable advanced compression'
            })
        
        # Check for archival opportunities
        old_data = await self.client.query_telemetry({
            'organization_id': organization_id,
            'time_range': {
                'end': (datetime.now() - timedelta(days=90)).isoformat()
            },
            'count_only': True
        })
        
        if old_data['count'] &gt; 1000000:
            recommendations.append({
                'type': 'archival',
                'records_affected': old_data['count'],
                'potential_savings': old_data['count'] * 0.1,  # Estimated
                'action': 'Archive data older than 90 days'
            })
        
        return {
            'current_usage': usage,
            'recommendations': recommendations,
            'estimated_total_savings': sum(r.get('potential_savings', 0) for r in recommendations)
        }

# Usage example
async def main():
    config = {
        'supabase_url': 'https://your-project.supabase.co',
        'supabase_key': 'your-key'
    }
    
    manager = AdvancedTelemetryManager(config)
    
    # Set up predictive monitoring
    result = await manager.setup_predictive_monitoring('agent_123')
    print(f"Predictive monitoring setup: {result}")
    
    # Bulk historical analysis
    agent_ids = ['agent_123', 'agent_456', 'agent_789']
    start_date = (datetime.now() - timedelta(days=30)).isoformat()
    end_date = datetime.now().isoformat()
    
    analysis = await manager.bulk_historical_analysis(agent_ids, start_date, end_date)
    print(f"Historical analysis complete: {analysis['agents_analyzed']} agents")
    
    # Storage optimization
    optimization = await manager.optimize_storage('org_123')
    print(f"Storage optimization recommendations: {len(optimization['recommendations'])}")

if __name__ == "__main__":
    asyncio.run(main())
</code></pre>
<hr>
<h2>Troubleshooting Guide</h2>
<h3>Common Issues and Solutions</h3>
<h4>High Latency in Telemetry Ingestion</h4>
<p><strong>Symptoms:</strong></p>
<ul>
<li>Slow response times for telemetry POST requests</li>
<li>Timeouts during batch ingestion</li>
<li>Delayed real-time notifications</li>
</ul>
<p><strong>Diagnosis:</strong></p>
<pre><code class="language-javascript">// Check ingestion performance
const performance = await supabase.functions.invoke('telemetry-performance-metrics')
console.log('Ingestion latency P95:', performance.data.ingestion_metrics.latency_metrics.p95)

// Check for bottlenecks
const bottlenecks = await supabase.functions.invoke('telemetry-bottleneck-analysis')
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li><strong>Use Batch Ingestion</strong>: Combine multiple data points into single requests</li>
<li><strong>Optimize Payload Size</strong>: Remove unnecessary metadata from telemetry data</li>
<li><strong>Implement Connection Pooling</strong>: Reuse database connections</li>
<li><strong>Check Network Latency</strong>: Verify network connectivity to Supabase</li>
<li><strong>Review Indexing</strong>: Ensure proper database indexes are in place</li>
</ol>
<h4>Missing Telemetry Data</h4>
<p><strong>Symptoms:</strong></p>
<ul>
<li>Gaps in telemetry timeline</li>
<li>Incomplete data sets in queries</li>
<li>Real-time subscriptions not receiving updates</li>
</ul>
<p><strong>Diagnosis:</strong></p>
<pre><code class="language-javascript">// Check data quality metrics
const quality = await supabase.functions.invoke('telemetry-quality-metrics', {
  body: { agent_id: 'agent_123', time_window: '24h' }
})

console.log('Data completeness:', quality.data.quality_metrics.completeness.score)
console.log('Missing points:', quality.data.quality_metrics.completeness.missing_points)
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li><strong>Verify Agent Connectivity</strong>: Check if IoT agents are online and connected</li>
<li><strong>Review Error Logs</strong>: Check for ingestion errors in logs</li>
<li><strong>Validate Data Format</strong>: Ensure telemetry data matches expected schema</li>
<li><strong>Check Rate Limits</strong>: Verify not hitting API rate limits</li>
<li><strong>Implement Retry Logic</strong>: Add retry mechanisms for failed ingestions</li>
</ol>
<h4>Poor Query Performance</h4>
<p><strong>Symptoms:</strong></p>
<ul>
<li>Slow telemetry queries</li>
<li>Timeouts on large data requests</li>
<li>High database CPU usage</li>
</ul>
<p><strong>Diagnosis:</strong></p>
<pre><code class="language-javascript">// Analyze query performance
const queryStats = await supabase.functions.invoke('telemetry-query-analysis', {
  body: {
    query_pattern: 'time_range_filter',
    time_period: '24h'
  }
})

console.log('Slow queries:', queryStats.data.slow_queries)
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li><strong>Add Time Range Filters</strong>: Always include time range in queries</li>
<li><strong>Use Appropriate Indexes</strong>: Ensure queries use database indexes</li>
<li><strong>Limit Result Sets</strong>: Use pagination and appropriate limits</li>
<li><strong>Implement Caching</strong>: Cache frequently accessed data</li>
<li><strong>Consider Aggregation</strong>: Use pre-aggregated data for dashboards</li>
</ol>
<h4>Real-time Subscription Issues</h4>
<p><strong>Symptoms:</strong></p>
<ul>
<li>WebSocket connections dropping</li>
<li>Delayed real-time updates</li>
<li>Missing subscription events</li>
</ul>
<p><strong>Diagnosis:</strong></p>
<pre><code class="language-javascript">// Check real-time metrics
const realtimeMetrics = await supabase.functions.invoke('telemetry-realtime-metrics')
console.log('Active subscriptions:', realtimeMetrics.data.active_subscriptions)
console.log('Connection count:', realtimeMetrics.data.connection_count)
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li><strong>Implement Reconnection Logic</strong>: Handle connection drops gracefully
2.# Telemetry API</li>
</ol>
<p>The Telemetry API provides comprehensive management of time-series data from IoT devices. This includes data ingestion, querying, aggregation, and real-time streaming capabilities.</p>
<h2>Overview</h2>
<p>The Telemetry system handles:</p>
<ul>
<li>High-volume data ingestion from IoT agents</li>
<li>Time-series data storage and indexing</li>
<li>Real-time data streaming and subscriptions</li>
<li>Flexible querying and aggregation</li>
<li>Data retention and archival policies</li>
<li>Integration with alerting and analytics systems</li>
</ul>
<h2>Base Endpoint</h2>
<pre><code>/rest/v1/telemetry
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
    "signal_strength": -65
  },
  "metadata": {
    "firmware_version": "1.4.2",
    "sensor_status": "normal",
    "calibration_applied": true
  }
}
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>