# Shopify Theme — readytodeploy01/shop

This repository manages the Shopify theme for your store with automated linting and deployment via GitHub Actions.

## How to Add Your Theme Files

1. **Clone this repo** to your local machine:
   ```bash
   git clone https://github.com/readytodeploy01/shop.git
   cd shop
   ```

2. **Unzip your theme** (`Theme.zip`) and copy the contents into the `theme/` directory. Your directory should look like:
   ```
   shop/
   ├── theme/
   │   ├── assets/
   │   ├── config/
   │   ├── layout/
   │   ├── locales/
   │   ├── sections/
   │   ├── snippets/
   │   ├── templates/
   │   └── .shopifyignore
   ├── .github/
   ├── .gitignore
   └── README.md
   ```

3. **Commit and push**:
   ```bash
   git add .
   git commit -m "Add theme files"
   git push origin main
   ```

## Setting Up GitHub Secrets

Go to your GitHub repo **Settings > Secrets and variables > Actions** and add:

| Secret Name | Value |
|---|---|
| `SHOPIFY_STORE_URL` | Your store URL, e.g. `my-store.myshopify.com` |
| `SHOPIFY_THEME_ACCESS_PASSWORD` | Theme Access password from Shopify Admin |
| `SHOPIFY_THEME_ID` | The ID of the theme to deploy to |

### How to get these values:

- **Store URL**: Your `*.myshopify.com` URL (found in Shopify Admin > Settings)
- **Theme Access Password**: Go to **Online Store > Themes > Theme Access** and create a password
- **Theme ID**: Go to **Online Store > Themes**, click on your theme, and grab the ID from the URL (e.g. `https://admin.shopify.com/store/my-store/themes/123456789` → ID is `123456789`)

## CI/CD Workflows

### Theme Check (Linting)
- Runs on every push and pull request to `main`
- Uses [Shopify Theme Check](https://github.com/Shopify/theme-check) to catch Liquid errors and best-practice violations

### Deploy to Shopify
- Runs automatically when you push to `main`
- Deploys the theme to your Shopify store using Shopify CLI
- Requires the GitHub Secrets above to be configured

## Local Development

To develop locally with live preview:

```bash
# Install Shopify CLI (if not installed)
npm install -g @shopify/cli @shopify/theme

# Start local dev server
shopify theme dev --path theme --store your-store.myshopify.com
```
