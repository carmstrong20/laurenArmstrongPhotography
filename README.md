# Lauren Armstrong Photography — Website

## First-time setup
1. `chmod +x download-images.sh && ./download-images.sh`
2. Open index.html in browser to preview locally

## Deploy to Netlify
Drag the entire `lauren-armstrong-photography/` folder to:
https://app.netlify.com/drop
Site goes live instantly with a .netlify.app URL.

## Custom domain
In Netlify dashboard → Domain Settings → add laurenarmstrongphotography.com

## Future: Client Portal (Netlify + Supabase)
When ready:
1. Create repo on GitHub, push project folder
2. Connect repo in Netlify (auto-deploys on every push)
3. `npm install -g netlify-cli` → `netlify init`
4. Enable Netlify Identity in dashboard (1 click, free up to 1,000 users)
5. Create project at supabase.com (free tier)
   - Tables: customers, orders, galleries, sessions
6. Add Netlify Functions folder: `/netlify/functions/`
   - contact-form.js → receives form, writes to Supabase
   - gallery-auth.js → validates Netlify Identity token, returns gallery URL
