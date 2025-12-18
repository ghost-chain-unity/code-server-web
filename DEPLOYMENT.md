# Deployment Guide

Deploy code-server to production on Replit.

## 📋 Deployment Checklist

- [x] code-server installed and running
- [x] Port 5000 configured
- [x] Mobile-first UI optimized
- [x] Documentation complete
- [ ] Deploy to production (coming next)

## 🚀 Deploy Using Replit's Publish Feature

### Step 1: Configure Deployment

The deployment configuration has been set up. Verify in the Replit dashboard:
- Click "Publish" button
- Select deployment target

### Step 2: Security Settings

**Current Settings:**
- Authentication: Disabled
- HTTPS: Disabled

**For Production:**
1. Enable authentication:
   ```yaml
   auth: password
   ```

2. Enable HTTPS:
   - Use reverse proxy with SSL
   - Or use ngrok for tunneling

### Step 3: Deploy

1. Click "Publish" in Replit dashboard
2. Replit handles deployment automatically
3. Get public URL for sharing

## 🔐 Security Recommendations

### For Public Deployments

1. **Enable Authentication**:
   ```yaml
   # ~/.config/code-server/config.yaml
   auth: password
   password: [your-secure-password]
   ```

2. **Use HTTPS**:
   ```yaml
   cert: /path/to/cert.pem
   cert-key: /path/to/key.pem
   ```

3. **Restrict Access**:
   - Use firewall rules
   - Use VPN for sensitive work
   - Limit user access

4. **Rate Limiting**:
   Set in reverse proxy or cloud provider

### For Team Access

1. Use Coder (https://coder.com):
   - Centralized deployment
   - User management
   - Multi-instance support

2. Use SSH tunneling:
   ```bash
   ssh -L 5000:localhost:5000 user@server
   ```

## 📊 Performance Tuning for Production

### Memory Optimization

```bash
export NODE_OPTIONS="--max-old-space-size=1024"
code-server --bind-addr 0.0.0.0:5000
```

### Connection Optimization

```yaml
# ~/.config/code-server/config.yaml
disable-telemetry: true
disable-update-check: true
```

## 🔍 Monitoring

### Check Server Health

```bash
# Check if running
curl http://localhost:5000/

# View logs
journalctl -u code-server@runner -f

# Check resource usage
htop
```

### Set Up Monitoring (Optional)

```bash
# Install monitoring tools
npm install -g pm2
pm2 start code-server
pm2 logs
pm2 monit
```

## 🆘 Troubleshooting Production Issues

### Issue: High Memory Usage

**Solution:**
1. Limit memory: `NODE_OPTIONS="--max-old-space-size=512"`
2. Close unused files
3. Disable heavy extensions

### Issue: Slow Connections

**Solution:**
1. Move closer to server geographically
2. Use CDN for static assets
3. Optimize network settings

### Issue: Frequent Disconnects

**Solution:**
1. Increase connection timeout
2. Use persistent connection
3. Check network stability

## 📈 Scaling

### For Multiple Users

Use Coder (https://coder.com):
```bash
# Official deployment platform
# Handles user management, workspaces, and scaling
```

### Manual Scaling

```bash
# Run multiple instances on different ports
code-server --bind-addr 0.0.0.0:5001 --user-data-dir /data/user1
code-server --bind-addr 0.0.0.0:5002 --user-data-dir /data/user2
```

## 🔄 Backup & Recovery

### Backup User Data

```bash
# Backup settings and extensions
tar -czf code-server-backup.tar.gz ~/.config/code-server ~/.local/share/code-server

# Restore
tar -xzf code-server-backup.tar.gz -C ~/
```

### Backup Workspace

```bash
# Backup entire workspace
tar -czf workspace-backup.tar.gz ~/workspace
```

## 📚 Post-Deployment

### Maintenance

1. **Keep Updated**: Monitor for new releases
   ```bash
   code-server --version
   ```

2. **Monitor Performance**: Check logs regularly

3. **User Support**: Provide mobile quick reference to users

### Documentation for Users

Share these with your users:
- [README.md](./README.md) - Getting started
- [MOBILE_QUICK_REFERENCE.md](./MOBILE_QUICK_REFERENCE.md) - Mobile usage

## 🎯 Deployment Platforms

### Replit (Current)
- ✅ Easy one-click deploy
- ✅ Built-in monitoring
- ✅ Automatic scaling
- See Replit dashboard → Publish

### Cloud Providers

**AWS:**
```bash
# Use EC2 instance with code-server
aws ec2 run-instances --image-id ami-xxx --instance-type t3.micro
```

**Google Cloud:**
```bash
# Use Compute Engine
gcloud compute instances create code-server --machine-type e2-micro
```

**Azure:**
```bash
# Use Virtual Machine
az vm create --resource-group mygroup --name code-server
```

**DigitalOcean:**
```bash
# Use Droplet
doctl compute droplet create code-server --region nyc3 --size s-1vcpu-1gb
```

## 📞 Support & Resources

- **Replit Deploy Docs**: https://docs.replit.com/hosting/deploying-http-servers
- **code-server Docs**: https://coder.com/docs/code-server
- **Coder Platform**: https://coder.com

---

## Summary

✅ **Production-Ready Setup**

Your code-server is ready to deploy:
1. Use Replit's Publish button for easy deployment
2. Consider security settings for production
3. Monitor performance and user usage
4. Share mobile quick reference with users

**Next Steps:**
1. Click "Publish" in Replit dashboard
2. Get public URL
3. Share with users
4. Enjoy remote development! 🎉

