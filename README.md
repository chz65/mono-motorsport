# Mono Motorsport website

Static website for monomotorsport.com, deployed to Azure Static Web Apps by GitHub Actions on every push to `main`.

## Folder layout

```
src/                         The website (this folder is what gets deployed)
  index.html                 The page, including all team data
  staticwebapp.config.json   Azure routing and headers
  assets/
    hero.jpg                 Header photo
    logo.png, mark.png       Logos
    icon.png                 Browser tab icon
    drivers/<driver-id>.jpg  Driver photos
.github/workflows/
  azure-static-web-apps.yml  Deploy pipeline
```

## Editing the site

All team content lives in `src/index.html`, near the bottom, in the block marked `EDIT YOUR TEAM DATA HERE`:

- `DRIVERS`: name, race number, class, nationality flags, home town, chassis, engine, year joined and bio. Leave a field as `""` to hide it.
- `RESULTS`: latest race results, each with a link to the session on Alpha Race Hub.
- `TROPHIES`: championship titles, podiums and highlights for drivers and the team.
- `PHOTOS`: driver photos. Add the image to `src/assets/drivers/` and add an entry using the driver's id.

To preview locally, open `src/index.html` in a browser.

## One-time setup

### 1. Push to GitHub

Create an empty repository on GitHub (for example `mono-motorsport-website`), then from this folder:

```
git init -b main
git add .
git commit -m "Initial site"
git remote add origin https://github.com/<your-account>/mono-motorsport-website.git
git push -u origin main
```

The first push runs the workflow and fails, because the Azure token isn't set up yet. That's expected.

### 2. Create the Static Web App in Azure

1. In the Azure portal, choose **Create a resource**, then **Static Web App**.
2. Pick a subscription and resource group, name it `mono-motorsport`, and choose the **Free** plan.
3. Under **Deployment details**, set Source to **Other**. This uses the workflow already in this repo instead of Azure generating a second one.
4. Choose **Review + create**, then **Create**.
5. Open the new resource and select **Manage deployment token**. Copy the token.

### 3. Add the token to GitHub

In the GitHub repository, go to **Settings**, **Secrets and variables**, **Actions**, **New repository secret**:

- Name: `AZURE_STATIC_WEB_APPS_API_TOKEN`
- Value: the token from step 2

Then go to the **Actions** tab, open the failed run and select **Re-run all jobs** (or push any change). The site appears at the `*.azurestaticapps.net` address shown on the Azure resource's overview page.

### 4. Connect monomotorsport.com

In the Static Web App, open **Custom domains** and select **Add**:

- `www.monomotorsport.com`: add a CNAME record at your DNS provider pointing to the `*.azurestaticapps.net` address.
- `monomotorsport.com` (no www): Azure asks you to add a TXT record to prove ownership, then an ALIAS/ANAME record (or A record, if your DNS provider doesn't support ALIAS) as shown in the portal.

Azure issues and renews the HTTPS certificates automatically once the records are in place.

## How deployment works

- Every push to `main` deploys the site.
- Every pull request into `main` gets its own preview address, posted as a comment on the pull request, which is removed when the pull request closes.
- You can also run the deployment by hand from the **Actions** tab (**Run workflow**).
