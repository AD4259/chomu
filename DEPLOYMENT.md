# Vercel Deployment Guide

## Prerequisites

1. **Node.js** - Install from [nodejs.org](https://nodejs.org/)
2. **MongoDB Atlas** - Free cloud database
3. **Vercel Account** - Sign up at [vercel.com](https://vercel.com)

## Step 1: Set up MongoDB Atlas

1. Go to [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a free account
3. Create a new cluster
4. Create a database user
5. Get your connection string
6. Add your IP address to the whitelist

## Step 2: Environment Variables

Create these environment variables in Vercel:

### Required Variables:
- `MONGODB_URI` - Your MongoDB Atlas connection string
- `JWT_SECRET` - A random secret string for JWT tokens

### Optional Variables:
- `CLOUDINARY_CLOUD_NAME` - For cloud image storage
- `CLOUDINARY_API_KEY` - Cloudinary API key
- `CLOUDINARY_API_SECRET` - Cloudinary API secret
- `STRIPE_SECRET_KEY` - For payment processing
- `STRIPE_PUBLISHABLE_KEY` - Stripe publishable key

## Step 3: Deploy to Vercel

### Option 1: Deploy via Vercel CLI

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Deploy:
```bash
vercel --prod
```

### Option 2: Deploy via GitHub

1. Push your code to GitHub
2. Connect your GitHub repo to Vercel
3. Vercel will automatically deploy

## Step 4: Configure Environment Variables in Vercel

1. Go to your Vercel dashboard
2. Select your project
3. Go to Settings > Environment Variables
4. Add the variables listed above

## Step 5: Test Your Deployment

1. Visit your Vercel URL
2. Test user registration
3. Test product browsing
4. Test admin panel

## Troubleshooting

### Common Issues:

1. **MongoDB Connection Error**
   - Check your MONGODB_URI
   - Ensure IP whitelist includes Vercel's IPs

2. **Build Errors**
   - Check that all dependencies are in package.json
   - Ensure Node.js version is compatible

3. **API Routes Not Working**
   - Verify vercel.json configuration
   - Check environment variables

### Support:
- Vercel Documentation: https://vercel.com/docs
- MongoDB Atlas Documentation: https://docs.atlas.mongodb.com

## Post-Deployment

1. Set up a custom domain (optional)
2. Configure analytics
3. Set up monitoring
4. Test all features thoroughly
