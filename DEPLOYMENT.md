# Vercel Deployment Guide

This guide explains how to deploy the Payload Multi-Tenant application to Vercel.

## Prerequisites

- Vercel account
- MongoDB Atlas database (or other MongoDB hosting)
- Domain names for tenants (optional)

## Environment Variables

For Vercel deployment, you need to set the following environment variables in your Vercel project settings:

### Required Variables
- `DATABASE_URI`: Your MongoDB connection string (e.g., `mongodb+srv://username:password@cluster.mongodb.net/dbname`)
- `PAYLOAD_SECRET`: A secure random string for encryption (e.g., generate with `openssl rand -base64 32`)
- `PAYLOAD_PUBLIC_SERVER_URL`: Your Vercel deployment URL (e.g., `https://your-app.vercel.app`)

### Optional Variables
- `SEED_DB`: Set to `true` to seed the database with sample data on first deployment
- `NODE_OPTIONS`: `--no-deprecation` (already configured in vercel.json)

## Deployment Steps

1. **Connect your repository to Vercel**
   - Import your GitHub/GitLab repository to Vercel
   - Vercel will automatically detect the Next.js configuration

2. **Configure Environment Variables**
   - Go to your project settings in Vercel
   - Add all required environment variables in the "Environment Variables" section

3. **Deploy**
   - Vercel will automatically build and deploy your application
   - The build process uses the commands defined in `vercel.json`

4. **Configure Custom Domains (Optional)**
   - If using domain-based tenants, add custom domains in Vercel
   - Update your DNS records to point to Vercel

## Domain-Based Tenants on Vercel

If you want to use domain-based tenant functionality:

1. Add custom domains for each tenant in Vercel project settings
2. Update the `PAYLOAD_PUBLIC_SERVER_URL` to match your primary domain
3. Ensure your tenants in the database have the correct domain values

## Database Considerations

- Use MongoDB Atlas or another cloud MongoDB provider
- Ensure your database allows connections from Vercel's IP ranges
- Consider using Vercel's serverless functions with appropriate timeout settings

## Troubleshooting

### Build Issues
- Ensure all environment variables are set correctly
- Check that your MongoDB connection string is valid
- Verify that the build completes locally first

### Runtime Issues
- Check Vercel function logs for errors
- Verify database connectivity
- Ensure CORS settings are appropriate for your domains

## Performance Optimization

- The `vercel.json` file configures appropriate function timeouts for Payload APIs
- Consider using Vercel's edge network for static assets
- Monitor function performance and adjust timeouts if needed

## Security Considerations

- Use strong, unique values for `PAYLOAD_SECRET`
- Restrict database access to Vercel IP ranges
- Regularly update dependencies
- Monitor for security vulnerabilities
