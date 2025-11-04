# 🚀 Deployment Checklist

Complete this checklist before deploying to production.

---

## Pre-Deployment (Choose One Strategy)

### Strategy: Railway Backend Only ⭐ (RECOMMENDED)

- [ ] Read `RAILWAY_QUICK_START.md`
- [ ] Railway CLI installed: `npm i -g @railway/cli`
- [ ] Railway account created at https://railway.app
- [ ] Authenticated: `railway login`
- [ ] Backend config file exists: `backend/railway.toml`
- [ ] Python environment built: `backend/.venv` ✅ Already done
- [ ] Backend dependencies installed ✅ Already done
- [ ] `BASIC_AUTH_PASSWORD` password decided
- [ ] `BASIC_AUTH_USERNAME` decided (default: openhands)

### Strategy: Fly.io Full-Stack

- [ ] Read `PRODUCTION_GUIDE.md` or `DEPLOY_QUICK_START.md`
- [ ] Fly CLI installed: `brew install flyctl`
- [ ] Fly.io account created
- [ ] Authenticated: `fly auth login`
- [ ] Frontend built: `frontend/dist/` ✅ Already done
- [ ] Backend dependencies installed ✅ Already done
- [ ] `BASIC_AUTH_PASSWORD` password decided
- [ ] `BASIC_AUTH_USERNAME` decided (default: openhands)
- [ ] `fly.toml` configured ✅ Already done
- [ ] Dockerfile ready ✅ Already done

### Strategy: Both Platforms

- [ ] Complete "Railway Backend Only" checklist above
- [ ] Complete "Fly.io Full-Stack" checklist above
- [ ] Frontend API endpoint documented
- [ ] CORS headers understood
- [ ] Rollback plan in place

---

## Installation & Configuration

### Railway Backend Setup

```bash
[ ] npm i -g @railway/cli
[ ] railway login
[ ] cd /project/workspace/OpulentiaAI/Vibe
[ ] railway init
[ ] railway variables set BASIC_AUTH_PASSWORD="your-password"
[ ] railway variables set BASIC_AUTH_USERNAME="openhands"
```

### Fly.io Full-Stack Setup

```bash
[ ] brew install flyctl  (or equivalent for your OS)
[ ] fly auth login
[ ] fly app create openvibe
[ ] fly volumes create data_volume --region ewr
[ ] fly secrets set BASIC_AUTH_PASSWORD="your-password"
[ ] fly secrets set BASIC_AUTH_USERNAME="openhands"
```

---

## Configuration Files Review

### Railway Configs

- [ ] `backend/railway.toml` exists
  - [ ] Builder: `RAILPACK`
  - [ ] Start command: gunicorn with 2 workers
  - [ ] Health checks configured

- [ ] `railway.toml` exists (if doing full-stack)
  - [ ] Builder: `DOCKERFILE`
  - [ ] Start command: `/entrypoint.sh`
  - [ ] Volume mounted at `/data`

### Fly.io Configs

- [ ] `fly.toml` exists
  - [ ] App name: `openvibe`
  - [ ] Region: `ewr` (or your choice)
  - [ ] Volume configured: `data_volume`
  - [ ] Min machines: 1

- [ ] `Dockerfile` exists
  - [ ] Multi-stage build
  - [ ] Node build stage
  - [ ] Final Ubuntu stage with nginx + python

- [ ] `nginx.conf` exists
  - [ ] Basic auth configured
  - [ ] API proxy to Flask
  - [ ] Frontend SPA routing

- [ ] `supervisord.conf` exists
  - [ ] Nginx process configured
  - [ ] Python backend process configured
  - [ ] Auto-restart enabled

---

## Environment Variables

### Required Variables (Set Before Deploy)

- [ ] `BASIC_AUTH_PASSWORD` = "secure-password"

### Optional Variables (With Defaults)

- [ ] `BASIC_AUTH_USERNAME` = "openhands"
- [ ] `LOG_LEVEL` = "INFO"
- [ ] `OPENHANDS_LOG_LEVEL` = "DEBUG" (optional)
- [ ] `MOCK_MODE` = "false"

### Verification

**For Railway:**
```bash
[ ] railway variables
```

**For Fly.io:**
```bash
[ ] fly secrets list -a openvibe
```

---

## Pre-Deployment Testing

### Backend Health Check

```bash
[ ] cd backend
[ ] source .venv/bin/activate
[ ] export DATA_DIR=`pwd`/data
[ ] python app.py &
[ ] sleep 2
[ ] curl http://localhost:5000/health
[ ] Response shows: {"status": "healthy"}
```

### Configuration Validation

- [ ] `railway.toml` is valid TOML
- [ ] `fly.toml` is valid TOML
- [ ] All file paths are correct
- [ ] No syntax errors

### Dependency Check

- [ ] Frontend dist built: `ls frontend/dist/index.html`
- [ ] Backend venv created: `ls backend/.venv/bin/python`
- [ ] All packages installed: `backend/.venv/bin/pip list | wc -l` > 150

---

## Deployment

### Railway Backend Deployment

```bash
[ ] cd /project/workspace/OpulentiaAI/Vibe/backend
[ ] railway up
[ ] Wait for "✅ Deployment successful" message
[ ] Check: railway status
[ ] View URL: railway open
```

### Fly.io Full-Stack Deployment

```bash
[ ] cd /project/workspace/OpulentiaAI/Vibe
[ ] fly deploy -a openvibe
[ ] Wait for "Deployed to openvibe" message
[ ] Check: fly status -a openvibe
[ ] View URL: fly open -a openvibe
```

---

## Post-Deployment Verification

### Health Checks

- [ ] Backend health endpoint responds: `/health`
- [ ] API endpoints accessible
- [ ] Frontend loads without errors
- [ ] Basic auth prompt appears

### Logging

**Railway:**
```bash
[ ] railway logs (shows recent logs)
[ ] railway logs --follow (shows streaming)
[ ] No ERROR or CRITICAL in logs
```

**Fly.io:**
```bash
[ ] fly logs -a openvibe (shows recent)
[ ] fly logs -a openvibe --tail (streaming)
[ ] No ERROR or CRITICAL in logs
```

### Functionality

- [ ] Frontend loads at https://[your-url]
- [ ] Login with configured credentials works
- [ ] API calls from frontend succeed
- [ ] Data persists in volume
- [ ] No 502 or 503 errors

### Dashboard Check

**Railway:**
- [ ] Visit https://railway.app
- [ ] Project visible
- [ ] Service running
- [ ] Metrics showing
- [ ] No critical alerts

**Fly.io:**
- [ ] Visit https://fly.io/dashboard
- [ ] App visible
- [ ] Status green
- [ ] Metrics showing
- [ ] No critical alerts

---

## Security

- [ ] `BASIC_AUTH_PASSWORD` is strong (>12 chars, mixed case)
- [ ] No hardcoded secrets in code
- [ ] Environment variables used for all sensitive data
- [ ] HTTPS enforced
- [ ] Basic auth enabled on all routes
- [ ] Health check endpoint accessible (no auth)
- [ ] No sensitive data in logs

---

## Monitoring Setup

### Railway Monitoring

- [ ] Dashboard bookmarked: https://railway.app
- [ ] Logs checked for errors
- [ ] Metrics viewed
- [ ] Cost dashboard reviewed
- [ ] Alerts considered for high CPU/memory

### Fly.io Monitoring

- [ ] Dashboard bookmarked: https://fly.io/dashboard
- [ ] Logs checked for errors
- [ ] Metrics viewed
- [ ] Cost dashboard reviewed
- [ ] Alerts set up for critical errors

---

## Documentation

- [ ] Deployment guide saved locally
- [ ] Quick start guide reviewed
- [ ] Troubleshooting section read
- [ ] Commands cheat sheet saved
- [ ] Team notified of deployment

---

## Post-Deployment (Next 24 Hours)

- [ ] Monitor logs for errors
- [ ] Test all major features
- [ ] Check error rates in dashboard
- [ ] Verify data persistence
- [ ] Performance meets expectations
- [ ] No memory leaks detected
- [ ] No unexpected restarts

---

## Troubleshooting Prep

### If Deployment Fails

1. [ ] Check logs: `railway logs` or `fly logs`
2. [ ] Check environment: `railway variables` or `fly secrets list`
3. [ ] Verify config files: `cat railway.toml` or `cat fly.toml`
4. [ ] Review error messages for clues
5. [ ] Check documentation troubleshooting section

### If App Won't Start

1. [ ] SSH into container: `railway shell`
2. [ ] Check processes: `supervisorctl status`
3. [ ] View system logs: `supervisorctl logs backend`
4. [ ] Test health manually: `curl http://localhost:8000/health`
5. [ ] Review `DEPLOYMENT_TROUBLESHOOTING.md`

### If Health Check Failing

1. [ ] SSH: `railway shell`
2. [ ] Verify port: `netstat -tuln | grep 8000`
3. [ ] Test endpoint: `curl http://localhost:8000/health`
4. [ ] Check gunicorn: `ps aux | grep gunicorn`
5. [ ] Review backend logs

---

## Rollback Plan

- [ ] Previous deployment ID noted
- [ ] Rollback command known: `railway redeploy [id]`
- [ ] Data backup location known
- [ ] Team knows how to rollback
- [ ] Expected time to rollback: < 5 minutes

---

## Success Criteria

After deployment, you have succeeded if:

✅ Application is accessible at public URL  
✅ HTTPS connection established  
✅ Basic auth login works  
✅ Frontend loads completely  
✅ API endpoints respond  
✅ Data persists across restarts  
✅ Logs show no errors  
✅ Health checks pass  
✅ Dashboard shows metrics  
✅ Cost tracking shows usage  

---

## Sign Off

- [ ] Deployment checklist completed
- [ ] All pre-deployment checks passed
- [ ] Deployment executed successfully
- [ ] Post-deployment verification passed
- [ ] Team notified of successful deployment
- [ ] Monitoring enabled
- [ ] Documentation updated

**Deployment Date:** _______________  
**Deployed By:** _______________  
**Platform:** Railway / Fly.io / Both  
**Version:** _______________  

---

## Next Steps

1. **Day 1:** Monitor logs and metrics closely
2. **Week 1:** Verify stability and performance
3. **Month 1:** Review costs and optimize if needed
4. **Ongoing:** Regular maintenance and updates

---

## Support

Need help?
- Railway docs: https://docs.railway.com
- Fly.io docs: https://fly.io/docs
- Troubleshooting: See RAILWAY_DEPLOYMENT.md or PRODUCTION_GUIDE.md
