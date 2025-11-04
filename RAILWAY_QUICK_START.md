# Railway Backend - Quick Start (5 Minutes)

## TL;DR Setup

### 1. Install Railway CLI
```bash
npm i -g @railway/cli
railway --version
```

### 2. Login & Initialize
```bash
railway login
cd /project/workspace/OpulentiaAI/Vibe
railway init
```

### 3. Deploy Backend
```bash
# Set required environment variable
railway variables set BASIC_AUTH_PASSWORD="your-secure-password"

# Deploy
railway up
```

### 4. Access
```bash
# Open public URL
railway open

# Stream logs
railway logs --follow

# SSH into container
railway shell
```

---

## Commands Cheat Sheet

```bash
# Initialize project
railway init

# Deploy
railway up                          # Deploy current service
railway up backend                  # Deploy specific service

# View logs
railway logs                        # All logs
railway logs --follow               # Stream logs
railway logs --tail 50              # Last 50 lines

# Status & Info
railway status                      # Show deployment status
railway variables                   # List all env vars
railway open                        # Open public URL in browser

# SSH / Shell Access
railway shell                       # SSH into container
railway shell -c "command"          # Run command in container

# Environment Variables
railway variables set KEY="value"   # Set variable
railway variables set KEY1="v1" KEY2="v2"  # Set multiple
railway variables unset KEY         # Delete variable

# Monitoring
railway metrics                     # View CPU/memory usage
railway redeploy <id>              # Redeploy specific version

# Local Development (forward traffic)
railway run python app.py           # Run locally with Railway vars
```

---

## Environment Variables Quick Ref

**Required:**
- `BASIC_AUTH_PASSWORD` - Authentication password

**Optional:**
- `BASIC_AUTH_USERNAME` - Authentication username (default: `openhands`)
- `LOG_LEVEL` - Log level: DEBUG, INFO, WARNING, ERROR
- `OPENHANDS_LOG_LEVEL` - SDK logging level
- `MOCK_MODE` - Set to `true` for testing without real keys

**Set them:**
```bash
railway variables set BASIC_AUTH_PASSWORD="password"
railway variables set LOG_LEVEL="DEBUG"
```

---

## 3 Deployment Strategies

### Option 1: Backend Only (Recommended)
- Backend: Railway Python service
- Frontend: Keep on Fly.io
- API endpoints called from frontend

```bash
cd backend
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up
```

### Option 2: Full Stack on Railway
- Everything in single Railway service
- Uses root `railway.toml` and Dockerfile
- Frontend + Backend combined

```bash
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up
```

### Option 3: Microservices
- Separate services for frontend and backend
- Private networking between them
- Independent scaling

```bash
# Backend service
railway init --name vibe-backend
railway up

# Frontend service
cd frontend
railway init --name vibe-frontend
railway up
```

---

## Common Tasks

### Deploy New Version
```bash
git push origin your-branch
railway up  # or automatic if webhook connected
```

### View Real-Time Logs
```bash
railway logs --follow
```

### SSH and Debug
```bash
railway shell

# Inside container:
supervisorctl status           # Check processes
curl http://localhost:8000/health  # Test health
cat /data/apps.json            # View data
```

### Rollback Deployment
```bash
railway status      # Show history
railway redeploy <deployment-id>
```

### Scale Resources
```bash
railway scale replicas 2       # 2 instances
# Or use dashboard: Project → Service → Deploy
```

### Update Environment
```bash
railway variables set LOG_LEVEL="DEBUG"
railway up  # Redeploy with new variable
```

---

## Troubleshooting

### Deployment Fails
```bash
railway logs
# Most likely: BASIC_AUTH_PASSWORD not set
railway variables set BASIC_AUTH_PASSWORD="password"
railway up --force
```

### App Won't Start
```bash
railway shell
supervisorctl status
# Restart if needed:
supervisorctl restart backend
```

### Health Check Failing
```bash
railway shell
curl http://localhost:8000/health
supervisorctl logs backend
```

### Volume/Data Issues
```bash
railway shell
ls -la /data
du -sh /data
```

### Can't SSH
```bash
railway login --force  # Re-authenticate
railway shell
```

---

## Configuration Files

- **`backend/railway.toml`** - Backend deployment config (Railpack builder)
- **`railway.toml`** - Full-stack config (Dockerfile builder)
- **`.railwayignore`** - Files to ignore during deployment

---

## Monitoring

**Dashboard:** https://railway.app
- View logs in real-time
- Monitor CPU/memory
- Check costs
- Manage deployments

**CLI:**
```bash
railway logs --follow
railway metrics
railway status
```

---

## Cost

**Railway Pricing:**
- 512MB free RAM/month included
- $0.000231/MB/hour after that
- Estimated for this backend: $2-5/month

**Cost Optimization:**
1. Lower resource allocation
2. Reduce Gunicorn workers (in `railway.toml`)
3. Monitor usage in dashboard

---

## Next Steps

1. **Deploy:**
   ```bash
   railway login
   cd /project/workspace/OpulentiaAI/Vibe
   railway init
   railway variables set BASIC_AUTH_PASSWORD="password"
   railway up
   ```

2. **Verify:**
   ```bash
   railway logs --follow
   railway open  # Visit URL
   ```

3. **Connect Frontend:**
   - Update API base URL to Railway backend
   - Test API calls
   - Deploy frontend

4. **Monitor:**
   - Check logs regularly
   - Set up dashboard alerts
   - Review costs weekly

---

## Full Reference

See `RAILWAY_DEPLOYMENT.md` for complete documentation
with advanced configuration, scaling, troubleshooting, and more.

---

**Backend ready to deploy to Railway! 🚀**
