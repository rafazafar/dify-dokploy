# Dify for Dokploy - Complete Deployment Package

This folder contains **everything you need** to deploy Dify on Dokploy successfully.

## 📁 What's Included

```
dokploy/
├── 📄 docker-compose.yaml        # Optimized for Dokploy
├── 📄 .env                       # Pre-configured environment
├── 📄 README.md                  # This file
├── 📁 nginx/
│   ├── 📄 docker-entrypoint.sh
│   ├── 📄 nginx.conf.template
│   ├── 📄 proxy.conf.template
│   ├── 📄 https.conf.template
│   └── 📁 conf.d/
│       └── 📄 default.conf.template
└── 📁 ssrf_proxy/
    ├── 📄 docker-entrypoint.sh
    └── 📄 squid.conf.template
```

## 🚀 Quick Deployment Steps

### 1. **Update Environment Variables**
Edit the `.env` file and update these critical settings:

```bash
# REQUIRED: Set your domain
DIFY_DOMAIN=your-domain.com

# REQUIRED: Set port to match Dokploy (default 8880)
NGINX_PORT=8880

# SECURITY: Change default passwords
SECRET_KEY=your-unique-secret-key
DB_PASSWORD=your-secure-password
REDIS_PASSWORD=your-secure-password
WEAVIATE_API_KEY=your-secure-key

# API URLs (update with your domain)
CONSOLE_API_URL=https://your-domain.com/console/api
CONSOLE_WEB_URL=https://your-domain.com
SERVICE_API_URL=https://your-domain.com/api
APP_API_URL=https://your-domain.com/api
APP_WEB_URL=https://your-domain.com
FILES_URL=https://your-domain.com/files
```

### 2. **Upload to Dokploy**
1. **Zip this entire folder**:
   ```bash
   zip -r dify-dokploy.zip dokploy/
   ```

2. **Or upload files individually**:
   - Upload `docker-compose.yaml`
   - Upload `.env` 
   - Upload `nginx/` folder (all files)
   - Upload `ssrf_proxy/` folder (all files)

### 3. **Deploy in Dokploy**
1. Create new "Docker Compose" application
2. Upload your files
3. Configure domain in Dokploy UI
4. Deploy!

## ⚙️ Configuration Details

### Port Configuration
- **Default**: Port `8880` (configured in .env)
- **Why**: Matches common Dokploy expectations
- **Change**: Update `NGINX_PORT` in .env if different

### Domain Setup
- Update `DIFY_DOMAIN` in .env
- Make sure DNS points to your Dokploy server
- Dokploy will handle SSL/HTTPS automatically

### Security Settings
**🚨 IMPORTANT**: Change these passwords before deployment!
- `SECRET_KEY` - Application encryption key
- `DB_PASSWORD` - PostgreSQL password  
- `REDIS_PASSWORD` - Redis password
- `WEAVIATE_API_KEY` - Vector database key

## 🔍 Verification Steps

After deployment, check:

1. **All containers running**:
   ```bash
   docker compose ps
   # Should show 8 containers: api, worker, web, db, redis, sandbox, ssrf_proxy, weaviate, nginx
   ```

2. **Nginx responding**:
   ```bash
   curl http://localhost:8880
   # Should return HTML response
   ```

3. **External access**:
   - Navigate to `https://your-domain.com`
   - Should see Dify setup screen

## 🛠️ Troubleshooting

### Common Issues

**502 Bad Gateway**
- Check `NGINX_PORT` matches Dokploy configuration
- Verify all containers are running

**Container fails to start**
- Check all files are uploaded correctly
- Verify .env file has correct values
- Check Dokploy logs for specific errors

**"No such file" errors**
- Make sure nginx/ and ssrf_proxy/ folders are uploaded
- Verify shell scripts have execute permissions

### File Requirements
All files in this package are **required**:
- Missing nginx files = nginx container fails
- Missing ssrf_proxy files = security/sandbox fails
- Missing templates = configuration fails

## 📋 Pre-Deployment Checklist

- ✅ Updated `.env` with your domain
- ✅ Updated `NGINX_PORT` (default 8880)
- ✅ Changed all default passwords
- ✅ DNS points to Dokploy server
- ✅ All files uploaded to Dokploy
- ✅ Domain configured in Dokploy UI

## 🎯 Why This Package Works

This package solves common Dokploy deployment issues:

1. **Port Conflicts**: Pre-configured for port 8880
2. **Missing Files**: Includes all required scripts/templates
3. **Configuration**: Optimized docker-compose for Dokploy
4. **Security**: Proper SSRF proxy configuration
5. **Routing**: Correct nginx templates for API/Web routing

## 📞 Support

If you encounter issues:
1. Check Dokploy application logs
2. Verify all files are uploaded
3. Confirm environment variables are set
4. Test container health: `docker compose ps`

This package contains everything needed for a successful Dify deployment on Dokploy!