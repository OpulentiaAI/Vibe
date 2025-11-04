# OpenHands Vibe - Production Deployment Guide

## ✅ Application Setup Complete

The application setup is now complete. All dependencies have been installed and the frontend has been built for production.

### Setup Summary
- ✅ Frontend dependencies installed (463 packages)
- ✅ Frontend built to `/frontend/dist/`
- ✅ Backend dependencies installed (155 packages)
- ✅ Python environment configured with uv
- ✅ All services verified and ready

---

## Production Deployment to Fly.io

### Prerequisites
- Fly.io account and CLI installed
- GitHub personal access token (for app creation via agent)
- Anthropic API key (for OpenHands agent)
- Fly.io API token (for deployment management)

### 1. Environment Variables

Set the following environment variables in your Fly.io deployment:

```bash
# Required for basic authentication
BASIC_AUTH_USERNAME=openhands           # Username for HTTP basic auth
BASIC_AUTH_PASSWORD=<your-password>     # Password for HTTP basic auth

# Optional: Logging configuration
LOG_LEVEL=INFO                          # One of: DEBUG, INFO, WARNING, ERROR
OPENHANDS_LOG_LEVEL=DEBUG              # Logging level for OpenHands SDK

# Optional: Mock mode (for testing without real API keys)
MOCK_MODE=false                         # Set to 'true' to enable mock mode
```

### 2. Deploy to Fly.io

The application is configured to deploy via Docker. The deployment includes:

**Frontend (React):**
- Built static assets served by nginx
- SPA routing configured with `try_files`
- Located at root path `/`

**Backend (Python Flask):**
- Gunicorn WSGI server on port 8000
- Proxied through nginx at `/api/*` and `/integrations/*`
- Health check endpoint at `/health`

**Deployment Command:**
```bash
# From the project root
fly deploy

# Or with specific options
fly deploy --ha=false  # Single machine in region
```

### 3. Architecture

```
┌─────────────────────────────────────────────────┐
│  Fly.io Load Balancer (HTTPS)                   │
└──────────────────┬──────────────────────────────┘
                   │ HTTP (port 80 inside container)
         ┌─────────▼──────────┐
         │   Nginx (port 80)  │
         │ • Basic Auth       │
         └─┬──────────────┬───┘
           │              │
      ┌────▼───┐      ┌───▼────────────┐
      │ React  │      │ Python Backend │
      │Frontend│      │ (Gunicorn)     │
      │:8000   │      │ :8000          │
      └────────┘      └────────────────┘
```

### 4. Volumes

The application requires persistent storage for application and riff data:

- **Mount Point:** `/data`
- **Volume Name:** `data_volume`

This is automatically configured in `fly.toml` and will persist:
- App configurations (`/data/apps.json`)
- Riff test data (`/data/riffs_test-app.json`)

### 5. Configuration Files

Key production configuration files:

- **fly.toml** - Fly.io deployment configuration
  - App name: `openvibe`
  - Primary region: `ewr` (edit as needed)
  - VM: 2 CPU (shared), 4GB RAM
  - HTTP service on port 80 with HTTPS enforced

- **Dockerfile** - Multi-stage production build
  - Builds React frontend in Node
  - Final image uses Ubuntu with nginx + Python
  - Includes all development tools for agent operations

- **nginx.conf** - Reverse proxy configuration
  - Basic authentication on all routes
  - Frontend SPA routing
  - API proxy to Python backend
  - Health check forwarding

- **supervisord.conf** - Process management
  - Manages nginx and Python Gunicorn processes
  - Auto-restart on failure
  - Logs to stdout for Fly.io

### 6. Production Checklist

Before deploying to production:

- [ ] Set `BASIC_AUTH_PASSWORD` environment variable
- [ ] Update `BASIC_AUTH_USERNAME` if desired (default: `openhands`)
- [ ] Review and update `fly.toml` for your requirements:
  - [ ] Change `primary_region` if needed
  - [ ] Adjust VM resources if necessary
  - [ ] Update `app` name if desired
- [ ] Test with mock mode first: `MOCK_MODE=true`
- [ ] Verify all required API keys will be available at runtime
- [ ] Set up secrets for sensitive environment variables:
  ```bash
  fly secrets set BASIC_AUTH_PASSWORD="your-secure-password"
  ```

### 7. Deployment Steps

**Step 1: Create Fly App (if new)**
```bash
fly app create openvibe
```

**Step 2: Create Data Volume**
```bash
fly volumes create data_volume --app openvibe --region ewr
```

**Step 3: Set Secrets**
```bash
fly secrets set BASIC_AUTH_PASSWORD="your-secure-password" --app openvibe
```

**Step 4: Deploy**
```bash
fly deploy --app openvibe
```

**Step 5: Monitor Deployment**
```bash
fly logs --app openvibe
fly status --app openvibe
```

### 8. Health Checks

The application exposes health check endpoints:

- **Backend:** `GET /health` or `GET /api/health`
- **Frontend:** `GET /`

Monitor these from Fly.io dashboard or via CLI:
```bash
fly ssh console -a openvibe
curl http://localhost/health
```

### 9. Performance Optimization

For production deployments:

1. **Scale machines:** Edit `fly.toml` to increase CPU/memory if needed
2. **Enable HA:** Set `min_machines_running = 2` for high availability
3. **Monitor resources:** Use Fly.io dashboard to track CPU and memory usage
4. **Adjust worker processes:** Edit `supervisord.conf` to increase Gunicorn workers:
   ```bash
   command=python3 -m gunicorn --bind 0.0.0.0:8000 --workers 4 app:app
   ```

### 10. Logs and Debugging

View application logs:
```bash
# Real-time logs
fly logs -a openvibe

# Previous logs with tail
fly logs -a openvibe --tail

# Export logs
fly logs -a openvibe > deployment.log
```

Set debug logging:
```bash
fly secrets set LOG_LEVEL=DEBUG OPENHANDS_LOG_LEVEL=DEBUG -a openvibe
fly deploy -a openvibe
```

### 11. Post-Deployment Access

Once deployed, access your application:
- **URL:** `https://openvibe.fly.dev` (or your custom domain)
- **Username:** `openhands` (or your configured BASIC_AUTH_USERNAME)
- **Password:** Your BASIC_AUTH_PASSWORD

### 12. Rollback

If deployment has issues:

```bash
# Check deployment history
fly history -a openvibe

# Rollback to previous version
fly releases -a openvibe
fly scale count 1 -a openvibe  # Or redeploy specific version
```

### 13. SSL/TLS

Fly.io automatically provides:
- Free SSL certificates via Let's Encrypt
- Automatic HTTPS enforcement (configured in fly.toml)
- All traffic encrypted end-to-end

### 14. Monitoring and Alerts

Set up monitoring:
```bash
# View metrics
fly metrics -a openvibe

# Set up alerts in Fly.io dashboard
# - CPU usage > 80%
# - Memory usage > 85%
# - HTTP errors > 5%
```

### 15. Troubleshooting

**Issue: Container won't start**
```bash
fly logs -a openvibe --since 10m
# Check BASIC_AUTH_PASSWORD is set
fly secrets list -a openvibe
```

**Issue: Backend returning 502**
```bash
fly ssh console -a openvibe
curl http://localhost:8000/health
supervisorctl status  # Check process status
```

**Issue: Frontend not loading**
- Check nginx logs in `fly logs`
- Verify `dist/` build output exists
- Check basic auth credentials

---

## Development Workflow

While developing, you can run services locally:

### Frontend Development
```bash
cd frontend
npm install  # Already done
npm run dev  # Starts Vite dev server at http://localhost:5173
```

### Backend Development
```bash
cd backend
source .venv/bin/activate  # Or: .venv/bin/activate on Windows
export DATA_DIR=`pwd`/data
python app.py  # Runs Flask dev server at http://localhost:5000
```

### Build for Production Locally
```bash
cd frontend
npm run build  # Creates dist/ directory

cd ../backend
# No build needed, Python app ready to run
.venv/bin/gunicorn --bind 0.0.0.0:8000 app:app
```

---

## Notes

- The application uses OpenHands agent SDK for code generation
- All API keys are validated at runtime
- Mock mode can be enabled for testing without real API credentials
- Data persists in `/data` volume on Fly.io
- Application logs stream to stdout for real-time monitoring

---

**Setup completed on:** November 4, 2025
**Application ready for:** Development and Production deployment
