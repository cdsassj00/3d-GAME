<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/192xU61d1nwn_PK92hVbl_tZgTd2K9GPv

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Deploy to GitHub Pages

This project is configured to automatically deploy to GitHub Pages when you push to the main branch.

### Setup Instructions:

1. **Merge the PR** - First, merge the pull request with the deployment configuration to the main branch
2. **Enable GitHub Pages** in your repository:
   - Go to **Settings** > **Pages**
   - Under **Build and deployment**, select:
     - Source: **GitHub Actions**
3. **Push to main branch** - The workflow will automatically trigger on pushes to main
4. **Wait for deployment** - Check the Actions tab to see the deployment progress
5. Your app will be available at: `https://cdsassj00.github.io/3d-GAME/`

### Manual Deployment:

You can also trigger a deployment manually:
1. Go to the **Actions** tab in your repository
2. Select the **Deploy to GitHub Pages** workflow
3. Click **Run workflow**

### Troubleshooting:

**Workflow not appearing?**
- Make sure you've merged the PR to the main branch
- The workflow file must be in `.github/workflows/` on the main branch

**Build failing?**
- Check the Actions tab for detailed error logs
- Ensure all dependencies are in package.json
- Verify the build runs locally with `npm run build`

**Site not loading?**
- Check that GitHub Pages is enabled in Settings > Pages
- Verify the base path in vite.config.ts matches your repository name
- Look for 404 errors in the browser console
- GitHub Pages can take a few minutes to deploy after the workflow completes
