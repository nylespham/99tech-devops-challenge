# Post Incident Report


The problems lay in nginx conf files misconfiguration:
- URL Match
- Backend Port
- Main page should be rendered as html content

## Originally:
- Firstly, backend container uses port 3000. Whereas, in the config port was 3001.
- Secondly, there was a mismatch between URL defined in Application API and Nginx Path. /api should point to http://api:3000/api/*. There should be one more location block to expose endpoint /staus that maps to http://api:3000/status

```
server {
    listen 80;
    # Should be rendered as html
    location = / {
        return 200 "Welcome to the platform\n";
    }
    # this line is incorrect
    location /api/ {
        proxy_pass http://api:3001;
    }
}
```

## After fix applied:
```
server {
    listen 80;

    location = / {
        add_header Content-Type text/html;
        return 200 "Welcome to the platform\n";
    }

    location /api/ {
        proxy_pass http://api:3000/api/;
    }

    location /status {
        proxy_pass http://api:3000/status;
    }

}
```

## Monitoring and Alerts

### Health Check Monitoring
- Implement synthetic monitoring to continuously test critical endpoints:
  - `GET /` - Main page availability and correct Content-Type header
  - `GET /api/users` - API functionality and database connectivity
  - `GET /status` - Service health check
- Alert on HTTP status codes != 200 or response time > threshold

### Infrastructure Monitoring
- **Nginx metrics**: Request rate, error rate (4xx/5xx), response times, upstream connection failures
- **Application metrics**: API endpoint latency, database connection pool status, Redis connection health
- **Container health**: CPU/memory usage, restart count, container state
- **Database monitoring**: Connection count, query performance, replication lag (if applicable)

### Alerting Strategy
- **Critical alerts** (immediate response):
  - All endpoints returning 5xx errors
  - Service unavailable for > 1 minute
  - Database connection failures
- **Warning alerts** (investigate within 15 minutes):
  - Error rate > 5%
  - Response time > 2 seconds
  - Upstream connection errors
- **Info alerts**:
  - Configuration changes detected
  - Container restarts

### Logging
- Centralized logging for nginx access/error logs and application logs
- Structured logging with correlation IDs for request tracing
- Log aggregation with tools like ELK stack or CloudWatch Logs

## Prevention Strategies

### 1. Automated Testing
- **Integration tests**: Test nginx routing to all backend endpoints in CI/CD pipeline
- **Contract tests**: Validate API endpoints match nginx configuration
- **Smoke tests**: Run after deployment to verify critical paths work
- **Load tests**: Ensure configuration handles expected traffic patterns

### 2. Configuration Management
- **Infrastructure as Code**: Store nginx configs in version control with peer review
- **Configuration validation**: Use `nginx -t` in CI pipeline before deployment
- **Templating**: Use tools like Helm or Ansible to generate configs from single source of truth
- **Schema validation**: Validate nginx configs against expected patterns

### 3. Deployment Practices
- **Blue-green deployments**: Test new configuration in staging environment first
- **Canary releases**: Gradually roll out configuration changes to subset of traffic
- **Automated rollback**: Detect failures and automatically revert to last known good config
- **Immutable infrastructure**: Build new containers with config baked in, never modify running containers

### 4. Documentation and Standards
- **API documentation**: Maintain OpenAPI/Swagger specs that match actual endpoints
- **Configuration standards**: Document nginx patterns and naming conventions
- **Runbooks**: Create incident response procedures for common issues
- **Architecture diagrams**: Keep updated diagrams showing request flow

### 5. Pre-Production Validation
- **Staging environment**: Mirror production setup for realistic testing
- **Configuration diff reviews**: Require approval for nginx config changes
- **Automated config sync checks**: Alert on drift between documented and actual configs
- **Port/endpoint inventory**: Maintain registry of services and their ports

### 6. Development Practices
- **Local development parity**: Use docker-compose to match production setup locally
- **Environment variables**: Externalize configuration (ports, hosts) to avoid hardcoding
- **Health check endpoints**: Standardize `/health` or `/status` across all services
- **Graceful degradation**: Design services to fail gracefully when dependencies are unavailable
