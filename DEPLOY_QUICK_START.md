# OpenHands Vibe - Quick Start Deployment

## TL;DR - Get to Production in 5 Minutes

### 1. Install Fly CLI
```bash
# macOS
brew install flyctl

# Linux
curl -L https://fly.io/install.sh | sh

# Verify
fly --version
```

### 2. Authenticate with Fly.io
```bash
fly auth login
# Opens browser to authenticate
```

### 3. Create and Deploy

```bash
# From project root (where fly.toml is located)
cd /path/to/OpulentiaAI/Vibe

# Create app (if first time)
fly app create openvibe

# Create persistent data volume
fly volumes create data_volume --region ewr

# Set the authentication password
fly secrets set BASIC_AUTH_PASSWORD="your-secure-password-here"

# Deploy!
fly deploy
```

### 4. Check Status
```bash
fly status -a openvibe
fly logs -a openvibe
```

### 5. Access Your App
```bash
fly open -a openvibe
# Opens https://openvibe.fly.dev

# Or manually:
# https://openvibe.fly.dev
# Username: openhands
# Password: your-secure-password-here
```

---

## Environment Variables Quick Reference

### Required
- `BASIC_AUTH_PASSWORD` - Password for basic HTTP authentication

### Optional
- `BASIC_AUTH_USERNAME` - Username (default: `openhands`)
- `LOG_LEVEL` - Logging level: `DEBUG`, `INFO`, `WARNING`, `ERROR` (default: `INFO`)
- `OPENHANDS_LOG_LEVEL` - OpenHands SDK log level
- `MOCK_MODE` - Set to `true` to bypass API key validation for testing

### Set Secrets
```bash
fly secrets set BASIC_AUTH_PASSWORD="password" -a openvibe
fly secrets set LOG_LEVEL="DEBUG" -a openvibe
```

---

## Common Tasks

### View Logs
```bash
fly logs -a openvibe --tail
```

### SSH into the Container
```bash
fly ssh console -a openvibe
# Then inside:
supervisorctl status     # See running processes
curl http://localhost/health
```

### Redeploy
```bash
fly deploy -a openvibe
```

### Scale Up
```bash
fly scale vm memory 8 -a openvibe    # 8GB RAM
fly scale vm cpus 4 -a openvibe      # 4 CPUs
```

### Rollback
```bash
fly releases -a openvibe
fly releases rollback -a openvibe
```

---

## Troubleshooting

### "Can't open app: not found"
```bash
fly app create openvibe
```

### "Volume not found"
```bash
fly volumes list -a openvibe
fly volumes create data_volume --region ewr -a openvibe
```

### "502 Bad Gateway"
```bash
fly ssh console -a openvibe
supervisorctl status
# Check if 'backend' is running, if not:
supervisorctl start backend
```

### "Application won't start"
```bash
fly logs -a openvibe --since 5m
# Most likely: BASIC_AUTH_PASSWORD not set
fly secrets set BASIC_AUTH_PASSWORD="password"
fly deploy -a openvibe
```

---

## What's Running

**Frontend:**
- React SPA served by Nginx at `/`
- Built assets in `/usr/share/nginx/html`
- Port: 80 (HTTP) → redirects to HTTPS

**Backend:**
- Python Flask + Gunicorn at `http://localhost:8000`
- Proxied by Nginx at `/api/*` and `/integrations/*`
- Process: Gunicorn with 1 worker (edit `supervisord.conf` for more)

**Services:**
- Nginx: Reverse proxy + Basic auth
- Supervisor: Process management
- Python Backend: Flask application

---

## Application Features

- **Apps Management** - Create and manage applications
- **Riffs** - Branch-based code changes with preview deployments
- **GitHub Integration** - Automatic repo creation and PR management
- **OpenHands Agent** - Autonomous code generation
- **Real-time Chat** - Communicate with the agent

---

## For Full Production Guide

See `PRODUCTION_GUIDE.md` for detailed configuration, monitoring, and troubleshooting.

---

**Setup Ready:** ✅ 
All dependencies installed and frontend built. Ready to deploy!
