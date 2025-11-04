# Deployment Options Comparison

Compare deployment strategies for OpenHands Vibe backend.

## Overview

You have three main options:

1. **Fly.io Full-Stack** - Frontend + Backend together
2. **Railway Backend Only** - Backend on Railway, Frontend on Fly.io
3. **Both Platforms** - Flexibility to scale independently

---

## Option 1: Fly.io Full-Stack (Original)

### What Gets Deployed
- ✅ React frontend (Nginx)
- ✅ Python backend (Gunicorn)
- ✅ Combined on single machine
- ✅ Shared volume for data

### Architecture
```
Fly.io Machine (Single VM)
├── Nginx (port 80) → frontend + API proxy
├── Python Backend (port 8000)
└── /data volume
```

### Pros
- Simple single-service deployment
- Shared volume easily accessible
- All-in-one dashboard
- Automatic SSL/TLS
- Basic auth built into nginx

### Cons
- Frontend blocks backend scaling
- Harder to scale backend independently
- Single machine failure affects everything
- Less granular resource control

### Setup Time
**10 minutes**

### Estimated Cost
**~$5-10/month**

### Commands
```bash
cd /project/workspace/OpulentiaAI/Vibe
fly deploy
```

### When to Use
- Small projects
- Development/staging
- Simple apps with balanced load
- Learning deployment

---

## Option 2: Railway Backend Only (NEW)

### What Gets Deployed
- ✅ Python backend on Railway
- ❌ Frontend stays on Fly.io
- ✅ Backend scales independently
- ✅ Railway volume for data

### Architecture
```
Fly.io                     Railway
├── React frontend    └─ Python backend
   (Nginx)               (Gunicorn)
   ↓ API calls ──────────────→ ↓
   |                           /data
   └─── CORS -----------→ 🔐 Auth
```

### Pros
- **Separate scaling** - Backend can scale up without frontend
- **Railway features** - Config-as-code, better Railpack support
- **Flexibility** - Could easily move frontend later
- **Cost efficient** - Pay for what you use
- **Better for agents** - More worker processes available

### Cons
- Two separate deployments to manage
- CORS needs to be configured correctly
- Frontend needs to know backend URL
- Slightly more complex setup

### Setup Time
**15 minutes** (with existing frontend on Fly.io)

### Estimated Cost
**~$3-8/month** (Railway backend only)

### Commands
```bash
# Terminal 1: Keep Fly.io frontend running (unchanged)
fly deploy -a openvibe  # Existing Fly.io app

# Terminal 2: Deploy Railway backend
cd backend
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up
```

### When to Use
- Backend-heavy applications
- Need independent scaling
- Planning microservices
- Want Railway's features for backend
- Heavy agent workloads

---

## Option 3: Both Platforms (Hybrid)

### What Gets Deployed
- ✅ Fly.io: Frontend (original)
- ✅ Railway: Backend (new)
- ✅ Independent scaling and monitoring
- ✅ Easy to swap or update either

### Architecture
```
Frontend (Fly.io)          Backend (Railway)
├── React             ├── Gunicorn
├── Nginx             ├── Flask
└── HTTPS             └── /data

Connected via: CORS + Public API endpoints
```

### Pros
- ✅ Best of both platforms
- ✅ Independent deployments
- ✅ Independent scaling
- ✅ Independent monitoring
- ✅ Easy A/B testing
- ✅ Can update backend without touching frontend

### Cons
- Two separate dashboards
- Two sets of environment variables
- CORS configuration required
- Slightly higher management overhead

### Setup Time
**20 minutes** (migrate from Option 1)

### Estimated Cost
**~$7-12/month** (combined)

### Commands
```bash
# Keep existing Fly.io deployment
fly logs -a openvibe

# Separate Railway deployment
railway logs --follow

# Manage both independently
fly deploy -a openvibe      # Update frontend
railway up                  # Update backend
```

### When to Use
- Production applications
- Need independent scaling
- Multiple teams (frontend/backend)
- Different deployment schedules
- Maximum flexibility

---

## Decision Matrix

| Factor | Fly.io Full-Stack | Railway Backend | Both Platforms |
|--------|-------------------|-----------------|-----------------|
| **Setup Time** | 10 min | 15 min | 20 min |
| **Complexity** | ⭐ Simple | ⭐⭐ Medium | ⭐⭐⭐ Flexible |
| **Cost** | $5-10/mo | $3-8/mo | $7-12/mo |
| **Backend Scaling** | ⚠️ Limited | ✅ Independent | ✅ Independent |
| **Frontend Scaling** | ✅ Easy | ✅ Easy | ✅ Easy |
| **Deployment Speed** | 🚀 Fastest | 🚀 Fast | ⏱️ Parallel |
| **Monitoring** | One dashboard | Railway only | Two dashboards |
| **CORS Config** | Not needed | Required | Required |
| **Best For** | Small projects | Backend-heavy | Production |

---

## Migration Path

### Start with Fly.io Full-Stack
Best for initial MVP and testing:

```bash
fly deploy
```

### Evolve to Railway Backend (Recommended)
When you need better backend scaling:

```bash
# Keep frontend on Fly.io
# Add backend to Railway
cd backend
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up

# Update frontend API endpoint to Railway URL
# Redeploy frontend
fly deploy -a openvibe
```

### Move to Full Hybrid (Optional)
If you need maximum flexibility:

```bash
# Both deployments active
fly logs -a openvibe          # Frontend
railway logs --follow         # Backend
```

---

## Configuration Files

### Fly.io (Root)
```bash
fly.toml              # Fly.io configuration
Dockerfile            # Full-stack build
nginx.conf            # Nginx reverse proxy
supervisord.conf      # Process management
entrypoint.sh         # Container startup
```

### Railway (Backend)
```bash
backend/railway.toml  # Backend-specific config
# Uses Dockerfile if in root, or Railpack detection
```

### Railway (Full-Stack)
```bash
railway.toml          # Root config for full-stack
Dockerfile            # Same as Fly.io
```

---

## Environment Variables

### Fly.io Setup
```bash
fly secrets set BASIC_AUTH_PASSWORD="password" -a openvibe
fly secrets set LOG_LEVEL="INFO" -a openvibe
```

### Railway Setup
```bash
railway variables set BASIC_AUTH_PASSWORD="password"
railway variables set LOG_LEVEL="INFO"
```

---

## Switching Between Options

### From Option 1 → Option 2

**Step 1:** Deploy backend to Railway
```bash
cd backend
railway init
railway variables set BASIC_AUTH_PASSWORD="password"
railway up
```

**Step 2:** Get Railway backend URL
```bash
railway open  # Copy the URL
```

**Step 3:** Update frontend to use Railway backend
```bash
# In frontend code, update API endpoint
# From: http://localhost:8000 or localhost API proxy
# To: https://your-railway-app.railway.app

git add .
git commit -m "Update backend API endpoint to Railway"
fly deploy -a openvibe
```

### From Option 1 → Option 3

**Already covered above** - just keep both active!

### From Option 2 → Option 1

**Step 1:** Move data from Railway to Fly.io
```bash
# Export from Railway
railway shell -c "cat /data/apps.json" > backup.json

# Upload to Fly.io
fly ssh console -a openvibe
# Inside: copy backup.json to /data/
```

**Step 2:** Deploy full-stack
```bash
fly deploy -a openvibe
```

**Step 3:** Stop Railway backend
```bash
railway destroy  # or just stop paying
```

---

## Comparison Table: Full Details

| Feature | Fly.io | Railway | Both |
|---------|--------|---------|------|
| **Frontend Hosting** | ✅ Nginx | ⭕ Possible | ✅ Yes |
| **Backend Hosting** | ✅ Gunicorn | ✅ Gunicorn | ✅ Both |
| **Data Volume** | ✅ Yes | ✅ Yes | ✅ Yes |
| **SSL/TLS** | ✅ Auto | ✅ Auto | ✅ Both Auto |
| **Config-as-Code** | `fly.toml` | `railway.toml` | Both |
| **CLI Quality** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Both great |
| **Docs Quality** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Excellent |
| **Community** | ⭐⭐⭐⭐ | ⭐⭐⭐ | Active |
| **Pricing** | Usage-based | Usage-based | Combined |
| **Auto-scaling** | Limited | Better | Both |
| **Health Checks** | ✅ Yes | ✅ Yes | Both |
| **Monitoring** | Dashboard | Dashboard | Two |
| **GitHub Integration** | ✅ Yes | ✅ Yes | Both |

---

## Cost Breakdown

### Fly.io Full-Stack
- **Compute:** 2 CPU, 4GB RAM = ~$5-8/month
- **Data Transfer:** Minimal = ~$0
- **Storage:** 1GB included, extra = $0.15/GB
- **Total:** ~$5-10/month

### Railway Backend Only
- **Compute:** 512MB RAM minimum = ~$0-2/month
- **Data Transfer:** Minimal = ~$0
- **Storage:** Default included = $0
- **Total:** ~$0-3/month (plus existing frontend costs)

### Both Platforms Combined
- **Fly.io Frontend:** ~$3-5/month
- **Railway Backend:** ~$2-5/month
- **Total:** ~$5-10/month (same or less than full-stack!)

---

## Recommendation for Jeremy

**Start with:** Option 1 (Fly.io Full-Stack)
- Simple to deploy and manage
- Already set up and ready
- Good for initial testing

**Move to:** Option 2 (Railway Backend)
- Better agent support
- Independent scaling
- Config-as-code
- Cost efficient

**Final:** Option 3 (Both Platforms)
- Maximum flexibility
- Production grade
- Scalable architecture

---

## Quick Decision Guide

**Q: Do you need independent backend scaling?**
- Yes → Option 2 or 3
- No → Option 1

**Q: Do you want config-as-code for backend?**
- Yes → Option 2 or 3
- No → Option 1

**Q: Are you planning microservices later?**
- Yes → Option 3
- No → Option 1 or 2

**Q: Need maximum flexibility?**
- Yes → Option 3
- No → Option 1 or 2

**Q: Want simplest setup?**
- Yes → Option 1
- No → Option 2 or 3

---

## Next Steps

### To Use Railway Backend:

1. **Read the guide:**
   ```bash
   cat RAILWAY_QUICK_START.md
   ```

2. **Deploy:**
   ```bash
   npm i -g @railway/cli
   railway login
   cd backend
   railway init
   railway variables set BASIC_AUTH_PASSWORD="password"
   railway up
   ```

3. **Test:**
   ```bash
   railway logs --follow
   railway open
   ```

### To Keep Fly.io Full-Stack:

1. **Deploy:**
   ```bash
   fly deploy -a openvibe
   ```

2. **Access:**
   ```bash
   fly open -a openvibe
   ```

---

**Choose what works best for your needs! 🚀**
