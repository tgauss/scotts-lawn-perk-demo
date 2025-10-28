# Scotts Lawn Care - Loyalty Program Campaign Microsite

A campaign microsite demonstrating the Scotts Lawn Care brand identity with Perk's receipt-driven loyalty platform.

---

## 📁 Project Structure

```
Scotts Lawn/
├── README.md                          # This file
├── SCOTTS_BRAND_GUIDE.md              # Scotts brand design system
├── CONTENT_ADAPTATION_STRATEGY.md     # Transformation strategy
├── TRANSFORMATION_SUMMARY.md          # Complete change log
├── SCOTTS_ASSETS_INVENTORY.md         # Scotts asset catalog
├── index.html                         # Main pitch site
│
├── assets/
│   ├── logos/
│   │   └── scotts-logo-white.png      # White logo for dark backgrounds
│   │
│   ├── products/
│   │   ├── ez-seed-patch-repair.jpg
│   │   ├── ez-seed-dog-spot.jpg
│   │   └── tall-fescue-grass-seed.jpg
│   │
│   └── fonts/
│       └── Lesley.woff                # Legacy font file
```

---

## 🎨 Brand Identity

### Colors
- **Scotts Green (Primary)**: `#028733` - Main brand color
- **Light Green**: `#10a34e` - Accents & gradients
- **Light Blue**: `#4495d2` - Hover states & highlights
- **White**: `#ffffff` - Backgrounds
- **Black**: `#000000` - Body text

### Typography
- **Headlines**: Acumin Pro (via Adobe TypeKit) - Professional sans-serif
- **Body**: Sofia Pro (via Adobe TypeKit) - Highly readable web font
- **Accent**: Acumin Pro bold with Scotts green color
- **TypeKit**: `https://use.typekit.net/dnv5ovg.css`

### Key Design Element
Headlines use **bold green accent** for emphasis:
```html
<h1>EVERY <span class="script-accent">Lawn</span> EVERY RETAILER</h1>
```
- Uppercase Acumin Pro for structure
- Bold Acumin Pro with green color for emphasis words

---

## 🚀 Quick Start

### 1. View Font Demo
Open `font-demo.html` in a browser to see:
- Typography system in action
- Color palette swatches
- Button styles and hover states
- Headline variations with script accents
- Campaign layout examples

### 2. Review Brand Guide
See [SCOTTS_BRAND_GUIDE.md](SCOTTS_BRAND_GUIDE.md) for:
- Scotts color palette
- Typography system
- Product categories
- Tone of voice
- Adaptation notes

### 3. Review Transformation
See [TRANSFORMATION_SUMMARY.md](TRANSFORMATION_SUMMARY.md) for:
- Font loading instructions
- @font-face declarations
- Usage patterns
- Alternative font options

---

## 📋 Documentation

| Document | Purpose |
|----------|---------|
| [BRAND_GUIDE.md](BRAND_GUIDE.md) | Complete brand design system |
| [assets/ASSETS_INVENTORY.md](assets/ASSETS_INVENTORY.md) | All downloaded assets with details |
| [assets/fonts/FONTS_SETUP.md](assets/fonts/FONTS_SETUP.md) | Typography implementation guide |
| [font-demo.html](font-demo.html) | Live typography demonstration |

---

## 🔧 Implementation Guide

### HTML Template Starter
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hudsonville Loyalty Program</title>

  <!-- Google Fonts - Bebas Neue -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&display=swap" rel="stylesheet">

  <style>
    /* Lesley Script Font */
    @font-face {
      font-family: 'Lesley';
      src: url('assets/fonts/Lesley.woff') format('woff');
      font-display: swap;
    }

    :root {
      --font-heading: 'Bebas Neue', sans-serif;
      --font-script: 'Lesley', cursive;
      --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      --color-primary: #102250;
      --color-secondary: #4495d2;
    }

    body {
      font-family: var(--font-body);
      margin: 0;
      padding: 0;
    }

    h1, h2, h3 {
      font-family: var(--font-heading);
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .script-accent {
      font-family: var(--font-script);
      text-transform: none;
      letter-spacing: 0;
    }

    .btn {
      font-family: var(--font-heading);
      text-transform: uppercase;
      letter-spacing: 1px;
      background: var(--color-primary);
      color: white;
      padding: 10px 30px;
      border-radius: 100px;
      border: none;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    .btn:hover {
      background: var(--color-secondary);
      color: var(--color-primary);
    }
  </style>
</head>
<body>
  <!-- Your content here -->
</body>
</html>
```

---

## ✨ Design Features

### Buttons
- Pill-shaped (100px border-radius)
- Navy background, white text
- Hover: Light blue background, navy text
- Uppercase Bebas Neue font

### Headlines
- Bebas Neue uppercase with 1px letter-spacing
- Script accent (Lesley) for emphasis words
- Three size options: 42px, 36px, 20px

### Product Cards
- Clean grid layout
- High-quality product imagery
- Consistent spacing and shadows

---

## 🚀 Deployment

### Deploy to Vercel

This project is ready for instant deployment to Vercel:

#### Option 1: Deploy via GitHub
1. Push to GitHub (already done)
2. Visit [vercel.com](https://vercel.com)
3. Click "Import Project"
4. Select this repository: `tgauss/hudsonville-perk-microsite`
5. Click "Deploy" (no configuration needed)

#### Option 2: Deploy via Vercel CLI
```bash
# Install Vercel CLI globally
npm install -g vercel

# Deploy from project directory
vercel

# For production deployment
vercel --prod
```

The site will be live at: `https://your-project.vercel.app`

#### Project Configuration
- ✅ `vercel.json` configured for static site deployment
- ✅ `.vercelignore` excludes unnecessary files
- ✅ All assets use relative paths
- ✅ Fully responsive design (mobile-ready)

---

## 🎯 Next Steps

1. **Deploy to Vercel**: One-click deployment ready
2. **Custom Domain**: Add your domain in Vercel dashboard
3. **Share**: Send live link to stakeholders
4. **Iterate**: Make updates and push to auto-deploy

---

## 📦 Assets Summary

- **2** Logo files (navy JPG, white SVG)
- **6** Product images (PNG format)
- **1** Custom font (Lesley.woff)
- **100%** Brand-accurate color palette
- **Full** design system documentation

---

## 🔗 Source

All assets and styling extracted from: https://www.hudsonvilleicecream.com/

**Brand Heritage**: Since 1926

---

## 💡 Key Brand Messages

- **"Real"** - Authentic ingredients (emphasized with script font)
- **Premium Quality** - Expert craftsmanship
- **Approachable** - Modern, friendly design
- **Heritage** - Trust and tradition since 1926

---

## 📞 Support

For questions about implementation or brand guidelines, refer to:
- [BRAND_GUIDE.md](BRAND_GUIDE.md) - Design decisions
- [assets/fonts/FONTS_SETUP.md](assets/fonts/FONTS_SETUP.md) - Font troubleshooting
- [font-demo.html](font-demo.html) - Visual reference

---

*Created: 2025-10-24*
*Ready for campaign content integration*
