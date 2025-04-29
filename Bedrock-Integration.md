# Amazon Bedrock Integration

## MVP Implementation

For MVP, we use Bedrock's Claude model for basic decision making:

### Core Functions

- Alert validation
- Simple pattern matching
- Basic remediation decisions

### Example Prompt Template

```python
BASIC_PROMPT = """
Alert Details:
- Type: {alert_type}
- Metric: {metric_value}
- Threshold: {threshold}

Should we:
1. Take immediate action?
2. Notify team?
3. Ignore as false positive?

Respond in JSON format.
"""
```

### Basic Configuration

```yaml
bedrock:
  model: anthropic.claude-v2
  max_tokens: 500
  temperature: 0.7
  response_format: json
```

## MVP Limitations

- Basic decision making only
- No complex pattern analysis
- Limited historical context
- Simple response templates
