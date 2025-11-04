# OpenHands Vibe - Railway Backend Deployment Guide

> **Note:** Railway configuration is now set up for the backend. This guide covers deploying the backend to Railway while keeping frontend deployment flexible.

## Overview

Railway is a modern infrastructure platform that makes it simple to deploy backend services. This guide covers deploying the OpenHands Vibe backend to Railway using their Config-as-Code approach.

### Why Railway for Backend?

- ✅ Config-as-Code (`railway.toml`) for reproducible deployments
- ✅ Automatic builds from Dockerfile or Railpack (no container registry needed)
- ✅ Effortless environment variable management
- ✅ Built-in monitoring and logs streaming
- ✅ Volume persistence for data storage
- ✅ Health check support
- ✅ Simple scaling and resource management

---

## Architecture

```
┌─────────────────────────────────────────┐
│  Railway Load Balancer (HTTPS)         │
└──────────────────┬──────────────────────┘
                   │
         ┌─────────▼─────────┐
         │  Python Backend   │
         │  (Gunicorn)       │
         │  Port: 8000       │
         └─────────┬─────────┘
                   │
         ┌─────────▼─────────┐
         │  /data Volume     │
         │ (Persistent)      │
         └───────────────────┘
```

### Optional Frontend Deployment

**Option A: Keep Frontend on Fly.io**
- Frontend: Fly.io (nginx + React)
- Backend: Railway (Python + Gunicorn)
- Connect via CORS

**Option B: Full Stack on Railway**
- Combine frontend and backend in single Railway service
- Use Dockerfile build strategy

**Option C: Separate Services**
- Frontend: Railway service (static files + nginx)
- Backend: Railway service (Python API)
- Private networking between services

---

## Quick Start - 5 Minutes

### 1. Install Railway CLI

```bash
# macOS/Linux
npm i -g @railway/cli

# Or download from https://railway.com/cli

# Verify
railway --version
```

### 2. Link to Railway

```bash
cd /project/workspace/OpulentiaAI/Vibe

# Login
railway login

# Create new project (or link existing)
railway init

# Select or create a project
# (follow the prompts)
```

### 3. Configure Backend

Railway will auto-detect the `railway.toml` file. Review the default configuration:

```bash
# Check current config
cat backend/railway.toml

# Or in root:
cat railway.toml
```

### 4. Set Environment Variables

```bash
# Add required environment variables
railway variables set BASIC_AUTH_PASSWORD="your-secure-password"
railway variables set BASIC_AUTH_USERNAME="openhands"
railway variables set LOG_LEVEL="INFO"

# Verify
railway variables
```

### 5. Deploy

```bash
# Deploy the backend
railway up

# Or specific service
railway up backend
```

### 6. Check Status

```bash
# View logs
railway logs

# Check service status
railway status

# Get public URL
railway open

# SSH into container (optional)
railway shell
```

---

## Configuration Files

### `railway.toml` (Root - Full Stack)

Located in project root for full-stack deployments:

```toml
[build]
builder = "DOCKERFILE"
dockerfilePath = "Dockerfile"

[deploy]
startCommand = "/entrypoint.sh"
restartPolicyMaxRetries = 5
healthchecks = { readiness = "/health", liveness = "/health" }

[[deploy.volumes]]
mountPath = "/data"
name = "data_volume"
```

**Configuration Options:**
- `builder` - Build strategy: `DOCKERFILE`, `RAILPACK` (automatic detection)
- `startCommand` - How to start your application
- `healthchecks` - Readiness and liveness probe endpoints
- `volumes` - Persistent storage mounts

### `backend/railway.toml` (Backend Only)

For backend-only deployment:

```toml
[build]
builder = "RAILPACK"

[deploy]
startCommand = "gunicorn --bind 0.0.0.0:8000 --workers 2 app:app"
healthchecks = { readiness = "/health", liveness = "/health" }
```

**Why RAILPACK for Backend?**
- Automatically detects Python from `pyproject.toml`
- Installs dependencies with uv (faster than pip)
- Optimizes for production deployments
- Simpler than Dockerfile for pure Python services

---

## Environment Variables

Set these in Railway dashboard or via CLI:

### Required
```bash
railway variables set BASIC_AUTH_PASSWORD="your-secure-password"
```

### Optional
```bash
# Basic auth username (default: openhands)
railway variables set BASIC_AUTH_USERNAME="openhands"

# Logging configuration
railway variables set LOG_LEVEL="INFO"
railway variables set OPENHANDS_LOG_LEVEL="DEBUG"

# Testing mode (accepts any API key)
railway variables set MOCK_MODE="false"

# Python environment
railway variables set PYTHONUNBUFFERED="1"
```

### View All Variables
```bash
railway variables
```

### Update Variables
```bash
railway variables set VAR_NAME="new_value"
railway variables unset VAR_NAME
```

---

## Deployment Strategies

### Strategy 1: Backend Only (Recommended)

**Setup:**
- Backend: Railway
- Frontend: Fly.io (existing)
- Connect via public API endpoints

**Steps:**
```bash
cd /project/workspace/OpulentiaAI/Vibe/backend
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up
```

**Result:**
- Backend available at: `https://your-railway-app.railway.app`
- Frontend accesses backend via HTTP requests
- Easy to scale backend independently

### Strategy 2: Full Stack on Railway

**Setup:**
- Everything on Railway single service
- Uses root `railway.toml` with Dockerfile

**Steps:**
```bash
cd /project/workspace/OpulentiaAI/Vibe
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up
```

**Result:**
- Everything at single URL: `https://your-railway-app.railway.app`
- Nginx serves frontend and proxies API
- Simpler setup, single deployment point

### Strategy 3: Microservices (Advanced)

**Setup:**
- Frontend service on Railway (static files)
- Backend service on Railway (Python API)
- Private networking between services
- Separate scaling and deployments

**Steps:**
```bash
# Backend service
railway init --name vibe-backend
cd backend
railway up

# Frontend service (in separate Railway project directory)
railway init --name vibe-frontend
railway up
```

**Result:**
- Independent scaling
- Isolated logs and monitoring
- Private networking between services

---

## Health Checks

Railway uses health checks to determine if your service is ready and alive.

### Default Health Check Endpoints

Both configured in `railway.toml`:
```toml
healthchecks = { readiness = "/health", liveness = "/health" }
```

### Backend Health Endpoint

The Flask backend exposes:
```
GET /health
GET /api/health
```

Response:
```json
{
  "status": "healthy"
}
```

### Verify Locally

```bash
cd backend
source .venv/bin/activate
export DATA_DIR=`pwd`/data
python app.py &

# In another terminal
curl http://localhost:5000/health
# Response: {"status":"healthy"}
```

---

## Monitoring and Logs

### Real-Time Logs

```bash
# Stream all logs
railway logs

# Stream specific service
railway logs --service backend

# Follow logs
railway logs --follow

# Get logs in time range
railway logs --since "2025-11-04T00:00:00Z" --until "2025-11-04T01:00:00Z"
```

### Metrics

```bash
# View metrics via dashboard
# https://railway.app/project/{project-id}

# Or via CLI
railway status
```

### Railway Dashboard

1. Go to https://railway.app
2. Select your project
3. View:
   - Deployments history
   - Service logs (real-time)
   - Environment variables
   - Metrics (CPU, memory, requests)
   - Cost tracking

---

## Scaling and Performance

### Increase Resources

```bash
# View current config
railway services

# Increase replica count (horizontal scaling)
railway scale replicas 2

# Or edit in dashboard:
# Project → Service → Deploy → Replicas
```

### Worker Process Scaling

Adjust Gunicorn workers in `backend/railway.toml`:

```toml
[deploy]
startCommand = "gunicorn --bind 0.0.0.0:8000 --workers 4 app:app"
```

**Guidelines:**
- Workers = (2 × CPU cores) + 1
- Each worker handles ~4-8 concurrent requests
- More workers = higher memory usage

### Memory and CPU

Set via Railway dashboard:
1. Service settings
2. Deploy
3. Resource allocation
4. Choose preset or custom

**Recommended:**
- Development: 512MB RAM
- Production: 1-2GB RAM
- Heavy load: 4GB RAM+

---

## Volumes and Persistent Storage

### Data Volume

Configured in `railway.toml`:

```toml
[[deploy.volumes]]
mountPath = "/data"
name = "data_volume"
```

### What Gets Stored

- `apps.json` - Application configurations
- `riffs_test-app.json` - Test data
- Agent working directories
- User session data

### Accessing Stored Data

```bash
# SSH into container
railway shell

# View data
ls -la /data
cat /data/apps.json

# Download data locally
railway download /data/apps.json
```

### Backup Strategy

Railway automatically snapshots volumes. For manual backup:

```bash
# Export data
railway shell -c "cat /data/apps.json" > backup_apps.json

# Or use Railway backup feature in dashboard
# Project → Volumes → Backup
```

---

## Updates and Redeployment

### Deploy New Version

```bash
# Make changes to code
git add .
git commit -m "Update backend logic"
git push

# Redeploy (auto-triggered on push if webhook configured)
# Or manual:
railway up
```

### Rollback to Previous Deployment

```bash
# View deployment history
railway status

# Or in dashboard:
# Project → Service → Deployments

# Rollback
railway redeploy <deployment-id>
```

### Zero-Downtime Deployments

Railway automatically handles zero-downtime deployments:
1. New instance starts
2. Health checks pass
3. Traffic switches to new instance
4. Old instance shut down

---

## GitHub Integration (Optional)

Connect GitHub for automatic deployments:

1. Go to https://railway.app/dashboard
2. Select Project
3. Connect → GitHub
4. Select repository
5. Configure auto-deploy on push

**Benefits:**
- Automatic deployments on git push
- Pull request previews
- Automatic rollback on failed deployments

---

## Cost Optimization

### Railway Pricing
- **Usage-based:** Pay for CPU and memory usage
- **Included:** 512 MB free RAM per month
- **Network:** Outbound data costs

### Tips to Reduce Costs
1. **Reduce worker processes** - Fewer Gunicorn workers
2. **Lower resource allocation** - Start small, scale as needed
3. **Use caching** - Cache API responses
4. **Monitor usage** - View costs in dashboard
5. **Use spot pricing** - (When available)

---

## Troubleshooting

### Deployment Fails

```bash
# Check logs
railway logs

# Common issues:
# - BASIC_AUTH_PASSWORD not set
# - Port binding error
# - Dependency installation failure

# Solution:
railway variables set BASIC_AUTH_PASSWORD="password"
railway up --force
```

### Application Crashes

```bash
# Check recent logs
railway logs --tail 50

# View deployment history
railway status

# Check service health
railway shell
supervisorctl status
```

### Health Check Failing

```bash
# SSH and test health endpoint
railway shell
curl http://localhost:8000/health

# If failing, check logs:
supervisorctl logs backend
```

### Storage Issues

```bash
# Check volume usage
railway shell
du -sh /data

# List volume contents
ls -la /data

# Free up space (if needed)
rm /data/old_test_data.json
```

### API Not Responding

```bash
# Check if service is running
railway shell
supervisorctl status

# Restart services
supervisorctl restart all

# Check port binding
netstat -tuln | grep 8000
```

---

## Advanced Configuration

### Custom Build Script

Add to `backend/railway.toml`:

```toml
[build]
builder = "RAILPACK"
# Custom commands run before install
commands = ["echo 'Building backend...'"]
```

### Pre-deploy Hooks

Run migrations or setup tasks:

```toml
[deploy]
preDeployCommand = "python -m pytest tests/"
```

### Custom Domain

```bash
# In Railway dashboard
# Project → Service → Settings → Domain
# Add custom domain: api.yourdomain.com
```

### Private Networking

For microservices:

```bash
railway link <other-service-id>
```

Access internal service: `http://other-service:8000`

---

## Migration Guide

### From Fly.io to Railway

**Backend:**
1. Create `backend/railway.toml` (already done ✓)
2. `railway init` in project
3. Set environment variables
4. `railway up`

**Database/Volumes:**
1. Export data from Fly.io
2. Upload to Railway volume

**Environment Variables:**
```bash
# From Fly.io
fly secrets list -a openvibe

# To Railway
railway variables set VAR="value"
```

### From Heroku to Railway

Similar to Fly.io migration:
1. Set up `railway.toml`
2. Configure environment variables
3. Deploy with `railway up`

---

## Limits and Quotas

- **Max file size:** 1GB per request
- **Max memory:** 32GB (or your plan limit)
- **Max CPU:** 8 cores
- **Concurrent connections:** Depends on resources
- **Network timeout:** 30s
- **Build timeout:** 25 minutes

---

## Next Steps

1. **Install Railway CLI**
   ```bash
   npm i -g @railway/cli
   railway login
   ```

2. **Deploy Backend**
   ```bash
   cd /project/workspace/OpulentiaAI/Vibe
   railway init
   railway variables set BASIC_AUTH_PASSWORD="your-password"
   railway up
   ```

3. **Verify Deployment**
   ```bash
   railway logs
   railway open
   ```

4. **Connect Frontend**
   - Update frontend API endpoint to Railway backend URL
   - Test API calls from frontend
   - Deploy frontend separately

5. **Monitor**
   - Set up alerts in Railway dashboard
   - Monitor logs regularly
   - Track costs

---

## Resources

- **Railway Docs:** https://docs.railway.com
- **Config Reference:** https://docs.railway.com/reference/config-as-code
- **CLI Reference:** https://docs.railway.com/reference/cli-api
- **Pricing Calculator:** https://railway.com/pricing

---

## Support

For Railway-specific issues:
1. Check logs: `railway logs`
2. View status: `railway status`
3. SSH into container: `railway shell`
4. Check dashboard: https://railway.app
5. Railway Discord: https://railway.discord.gg

For OpenHands Vibe issues:
1. Check backend logs
2. Verify health endpoint: `railway shell -c "curl http://localhost:8000/health"`
3. Check environment variables: `railway variables`
4. Review deployment history: `railway status`

---

**Backend Ready for Railway Deployment! 🚀**
