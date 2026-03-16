# Environment Variables

EventLens avoids complex environment variable pollution by utilizing a central YAML configuration file (`eventlens.yaml`).

However, the file path location itself can be overridden via the environment using:
`EVENTLENS_CONFIG`

**Example:**
```bash
EVENTLENS_CONFIG=/app/config/prod-eventlens.yaml java -jar eventlens.jar
```

Alternatively, when deployed via Docker, you map the configuration folder securely:
```yaml
    environment:
      EVENTLENS_CONFIG: /app/eventlens.yaml
```

[Return Home](Home)
