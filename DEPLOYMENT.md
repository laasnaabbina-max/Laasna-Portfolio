# Deployment Guide for Ratna Abbina's Portfolio

## Quick Deployment Options

### Option 1: Deploy to Vercel (Recommended)

Vercel provides the best integration with Next.js and offers free hosting for personal projects.

#### Steps:

1. **Create GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Ratna Abbina Portfolio"
   git branch -M main
   git remote add origin https://github.com/laasnaabbina-max/portfolio.git
   git push -u origin main
   ```

2. **Deploy to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign in with your GitHub account
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will automatically detect Next.js and configure build settings
   - Click "Deploy"

3. **Your Portfolio URL**
   After deployment, you'll get a URL like:
   `https://portfolio-username.vercel.app` or custom domain

### Option 2: Deploy to Netlify

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop the `out` folder to Netlify
   - Or connect your GitHub repository

### Option 3: Deploy to GitHub Pages

1. **Install gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Add to package.json scripts**
   ```json
   "scripts": {
     "deploy": "gh-pages -d out"
   }
   ```

3. **Deploy**
   ```bash
   npm run build
   npm run deploy
   ```

## Pre-Deployment Checklist

### 1. Replace Resume PDF
- Replace `public/resume.pdf` with your actual resume
- Make sure it's named exactly `resume.pdf`

### 2. Add Favicon
- Replace `public/favicon.ico` with your favicon
- You can create one at [favicon.io](https://favicon.io)

### 3. Verify Contact Information
All contact information is already configured:
- ✅ Email: laasnaabbina@gmail.com
- ✅ LinkedIn: http://linkedin.com/in/ratna-a-bbina
- ✅ GitHub: https://github.com/laasnaabbina-max
- ✅ Phone: 425-610-7327

### 4. Test Locally
```bash
npm run dev
# Visit http://localhost:3000 to test
```

## Sharing with Recruiters

Once deployed, you can share your portfolio with recruiters using:

- **Primary URL**: Your Vercel/Netlify deployment URL
- **Email Signature**: Include the portfolio link
- **LinkedIn**: Add to your LinkedIn profile
- **Resume**: Include the portfolio URL on your resume

## SEO & Professional Features Included

✅ **Responsive Design** - Works on all devices
✅ **Professional Animations** - Smooth, engaging user experience
✅ **SEO Optimized** - Proper meta tags and descriptions
✅ **Fast Loading** - Optimized for performance
✅ **Professional Contact Links** - Direct access to all contact methods
✅ **Comprehensive Tech Stack Display** - Showcases all your skills
✅ **Detailed Experience** - Professional history with achievements
✅ **Modern Design** - Clean, contemporary aesthetic

## Maintenance

To update your portfolio:

1. Edit the content in `src/app/page.tsx`
2. Test locally with `npm run dev`
3. Push changes to GitHub (triggers auto-deployment on Vercel)

## Support

If you need help with deployment or customization:
- Check the [Next.js documentation](https://nextjs.org/docs)
- Refer to [Vercel documentation](https://vercel.com/docs)
- Review this project's README.md

Your portfolio is now ready to impress recruiters and showcase your expertise as a Lead AI/ML Engineer!