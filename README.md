# 🚀 Self-Healing Docker Monitor & AI Diagnostic System

![N8N Workflow](Screenshot%20From%202026-07-26%2000-23-26.png)

A sophisticated, production-ready N8N workflow that provides intelligent, automated monitoring and self-healing capabilities for Docker containers. Leverages AI-powered diagnostics (Mistral) to analyze container failures and automatically initiate recovery procedures with comprehensive Discord notifications.

## 🏆 Enterprise-Grade Features

### 🔄 Automated Container Health Monitoring
- **Continuous Monitoring**: Real-time container status checks every minute
- **Intelligent Filtering**: Smart detection of stopped, crashed, or unhealthy containers
- **Multi-Container Support**: Monitors entire Docker environments simultaneously

### 🧠 AI-Powered Diagnostics & Analysis  
- **Mistral AI Integration**: Advanced natural language processing for log analysis
- **Root Cause Analysis**: Intelligent identification of failure patterns and causes
- **Actionable Insights**: Clear, concise diagnostic summaries for operations teams

### ⚡ Automated Recovery System
- **Instant Restart**: Automatic container restart via Portainer API integration
- **Smart Recovery Logic**: Conditional restart based on AI diagnostic recommendations
- **Audit Trail**: Complete logging of all recovery actions and outcomes

### 📊 Real-Time Alerting & Reporting
- **Discord Integration**: Instant notifications with rich formatting and emojis
- **Comprehensive Incident Reports**: Detailed incident summaries with AI analysis
- **Operational Visibility**: Complete transparency into system health and actions

## 🛠️ Technical Architecture

```
┌─────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│                 │    │                     │    │                     │
│  Schedule       │───▶│  Portainer API      │───▶│  JavaScript Filter  │
│  Trigger        │    │  (Container List)   │    │  (Stopped Containers)│
│                 │    │                     │    │                     │
└─────────────────┘    └─────────────────────┘    └─────────────────────┘
                                                          │
                                                          ▼
┌─────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│                 │    │                     │    │                     │
│  Discord        │◀───│  Portainer API      │◀───│  Mistral AI         │
│  Notifications  │    │  (Restart Container)│    │  Diagnostics        │
│                 │    │                     │    │                     │
└─────────────────┘    └─────────────────────┘    └─────────────────────┘
                                                          ▲
                                                          │
                                                ┌─────────────────────┐
                                                │                     │
                                                │  Portainer API      │
                                                │  (Container Logs)   │
                                                │                     │
                                                └─────────────────────┘
```

## 📋 Prerequisites

### 🏗️ Infrastructure Requirements
- **N8N Instance** (v1.0+): Workflow automation platform
- **Portainer** (v2.0+): Docker management interface  
- **Docker Environment**: Production-ready container orchestration
- **Network Connectivity**: Secure API communication between services

### 🔐 API & Service Integrations
- **Mistral Cloud API**: AI-powered diagnostic capabilities
- **Discord Webhook**: Real-time alerting and notifications
- **Portainer API**: Container management and orchestration

### 🛡️ Security Requirements
- **API Authentication**: Secure token-based authentication
- **Network Security**: TLS/SSL encryption for all API communications
- **Access Control**: Principle of least privilege for API permissions

## Features

✅ **Automated Monitoring** - Checks container status every minute  
✅ **Intelligent Diagnostics** - AI-powered analysis of container logs using Mistral  
✅ **Auto-Restart** - Automatically restarts failed containers via Portainer  
✅ **Real-time Alerts** - Discord notifications with incident details and AI summaries  

## 🚀 Quick Start Deployment

### 1️⃣ Repository Setup
```bash
# Clone the repository
git clone https://github.com/your-username/self-healing-docker-monitor.git
cd self-healing-docker-monitor

# Review the workflow configuration
cat Self-Healing\ Docker\ Monitor\ \&\ AI\ Diagnostic\ System.json
```

### 2️⃣ N8N Import & Configuration
1. **Import Workflow**: Load the JSON file into your N8N instance
2. **Configure Credentials**: Set up all required API connections (see below)
3. **Validate Connections**: Test each integration endpoint
4. **Activate Workflow**: Enable the automated monitoring system

### 3️⃣ Credential Configuration

#### 🔐 Portainer API Setup
```bash
# Required permissions:
# - Container read access
# - Container restart privileges
# - Log access permissions
```

#### 🤖 Mistral AI Configuration
```bash
# API Key Requirements:
# - Valid Mistral Cloud account
# - Sufficient API credits for diagnostics
# - Appropriate model access permissions
```

#### 💬 Discord Webhook Setup
```bash
# Channel requirements:
# - Webhook creation permissions
# - Appropriate notification channel
# - Read/write permissions for bot
```

## ⚙️ Production Configuration

### Environment Variables (Recommended)
```bash
# Portainer Configuration
export PORTAINER_URL="http://your-portainer-instance:9000"
export PORTAINER_API_KEY="your_secure_api_token"
export PORTAINER_ENDPOINT_ID="3"

# Mistral AI Configuration  
export MISTRAL_API_KEY="your_mistral_api_key"
export MISTRAL_MODEL="mistral-large-latest"

# Discord Configuration
export DISCORD_WEBHOOK_URL="your_discord_webhook_url"
```

### 🔧 Advanced Configuration Options

#### Monitoring Interval Adjustment
```javascript
// In Schedule Trigger node:
{
  "interval": [
    {
      "field": "minutes", 
      "minutesInterval": 5  // Change to desired interval
    }
  ]
}
```

#### Log Analysis Depth  
```bash
# Modify tail parameter in HTTP Request2 node:
# Original: tail=50 (last 50 lines)
# Adjust based on needs: tail=100, tail=200, etc.
```

#### Custom Alert Thresholds
```javascript
// In JavaScript Filter node, add custom logic:
const customConditions = item.json.Status.includes('unhealthy') || 
                         item.json.State === 'exited';
return customConditions;
```

## 🧪 Testing & Validation

### 1. Unit Testing
```bash
# Test Portainer connectivity
curl -H "X-API-Key: $PORTAINER_API_KEY" \
     "$PORTAINER_URL/api/endpoints/$PORTAINER_ENDPOINT_ID/docker/containers/json"

# Test Mistral API connection  
curl -H "Authorization: Bearer $MISTRAL_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"mistral-large-latest","messages":[{"role":"user","content":"test"}]}' \
     "https://api.mistral.ai/v1/chat/completions"
```

### 2. Integration Testing
1. **Manual Trigger**: Execute workflow manually with test container
2. **Failure Simulation**: Stop a test container to trigger recovery
3. **Alert Verification**: Confirm Discord notifications are received
4. **Log Review**: Validate AI diagnostic output quality

### 3. Load Testing
- **Concurrent Containers**: Test with 10+ simultaneous container failures
- **API Rate Limits**: Verify compliance with Mistral and Portainer limits  
- **Performance Metrics**: Monitor workflow execution time and resource usage

## 📊 Monitoring & Metrics

### Key Performance Indicators
- **Container Uptime**: Percentage of time containers are healthy
- **Recovery Time**: Average time from failure detection to restoration
- **AI Accuracy**: Percentage of correct root cause identifications
- **Alert Volume**: Number of incidents handled per time period

### Operational Dashboards
- **N8N Execution Logs**: Workflow performance and error tracking
- **Portainer Metrics**: Container health and resource utilization  
- **Discord Channel**: Real-time incident notifications and history
- **Custom Metrics**: Business-specific monitoring requirements

## 🔒 Security Best Practices

### API Security
```bash
# Portainer API Token Security
- Use short-lived tokens with expiration
- Implement token rotation every 90 days
- Restrict token permissions to minimum required

# Mistral API Security  
- Monitor API usage and cost metrics
- Implement usage quotas and alerts
- Secure API keys in credential management systems
```

### Network Security
- **TLS Encryption**: Ensure all API communications use HTTPS
- **Network Segmentation**: Isolate monitoring infrastructure
- **Firewall Rules**: Restrict access to essential ports and services
- **VPN/Private Network**: Use private networking for internal APIs

### Access Control
- **Principle of Least Privilege**: Minimum required permissions
- **Multi-Factor Authentication**: Secure access to all management interfaces
- **Audit Logging**: Comprehensive logging of all operations
- **Regular Access Reviews**: Periodic permission audits

## 🚨 Incident Response

### Failure Scenarios & Mitigations

#### Portainer API Unavailable
```bash
# Fallback strategy: Implement health checks and failover
# Monitoring: Alert on API connectivity issues
# Recovery: Automatic retry logic with exponential backoff
```

#### Mistral API Rate Limiting  
```bash
# Strategy: Implement request queuing and throttling
# Monitoring: Track API usage and quota limits
# Mitigation: Fallback to basic restart without AI diagnostics
```

#### Discord Notification Failures
```bash
# Fallback: Email notifications or alternative alert channels
# Monitoring: Message delivery verification
# Recovery: Message queue with retry mechanism
```

## 📈 Performance Optimization

### Workflow Tuning
```javascript
// Optimize JavaScript execution
const optimizedFilter = containers.filter(item => 
  item.json.State !== 'running' && 
  item.json.Status !== 'healthy'
);

// Implement batching for large environments
const BATCH_SIZE = 10;
const batches = [];
for (let i = 0; i < stoppedContainers.length; i += BATCH_SIZE) {
  batches.push(stoppedContainers.slice(i, i + BATCH_SIZE));
}
```

### Resource Management
- **Memory Optimization**: Stream processing for large log files
- **API Efficiency**: Batch requests and implement caching
- **Concurrency Control**: Manage parallel container processing
- **Error Handling**: Robust retry logic and circuit breakers

## 🤝 Contributing

We welcome contributions to enhance this self-healing Docker monitoring system!

### Development Guidelines
1. **Fork the repository** and create a feature branch
2. **Follow existing patterns** for consistency
3. **Add comprehensive tests** for new functionality  
4. **Update documentation** for any changes
5. **Submit pull requests** with clear descriptions

### Areas for Improvement
- Additional AI model integrations (OpenAI, Anthropic, etc.)
- Enhanced notification channels (Slack, Teams, PagerDuty)
- Advanced diagnostic capabilities and pattern recognition
- Performance optimizations for large-scale deployments
- Additional container orchestration platform support

## 📄 License

MIT License - see LICENSE file for details.

## 🆘 Support

### Documentation
- 📖 [Full Documentation](CREDENTIALS_SETUP.md) - Detailed credential setup guide
- 🎥 [Video Tutorials]() - Step-by-step implementation videos
- 💬 [Discord Community]() - Real-time support and discussion

### Issue Reporting
Please report bugs, feature requests, or security issues via GitHub Issues with:
- Detailed description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Environment details and versions

### Enterprise Support
For production deployments and enterprise support, contact our team for:
- Custom implementation services
- Performance tuning and optimization  
- Security audits and compliance consulting
- 24/7 monitoring and support packages

---

**⭐ If you find this project useful, please give it a star on GitHub!**

*Built with ❤️ for the DevOps community*
