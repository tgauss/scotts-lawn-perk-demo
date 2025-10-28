# Scotts Lawn Care - Assets Inventory
*Site: Scotts x Perk Loyalty Platform Pitch*
*Created: 2025-10-28*

## Logo Assets

### Downloaded & Active
| File | Path | Size | Source | Usage |
|------|------|------|--------|-------|
| scotts-logo-white.png | `/assets/logos/scotts-logo-white.png` | 180KB | https://creatives.attn.tv/scotts/Scotts%20Logo%20Transparent%20Dropshadow%20%281%29_59157d19.png | Header, Footer |

### Needed (Optional)
- Scotts logo in Scotts green (for light backgrounds)
- Scotts logo SVG version (for scalability)

---

## Product Images

### Downloaded & Active
| Product | File | Path | Size | Source | Usage |
|---------|------|------|------|--------|-------|
| EZ Seed Patch & Repair | ez-seed-patch-repair.jpg | `/assets/products/` | 233KB | Scotts.com CDN | Product Grid Card 1 |
| EZ Seed Dog Spot Repair | ez-seed-dog-spot.jpg | `/assets/products/` | 222KB | Scotts.com CDN | Product Grid Card 2 |
| O.M. Scott & Sons Tall Fescue | tall-fescue-grass-seed.jpg | `/assets/products/` | 2.6MB | Scotts.com CDN | Product Grid Card 3 |

### Additional Products Available (Not Downloaded)
1. **Turf Builder WinterGuard** - Featured in JSON examples but no image
2. **EdgeGuard Spreader** - Mentioned in rewards but no image
3. **Weed & Feed Products** - Could enhance product variety
4. **Thick'R Lawn** - Popular product line
5. **Drought Tolerant Mix** - Sustainable option

---

## Fonts

### Active Fonts
| Font | Source | Weights | Usage |
|------|--------|---------|-------|
| Monoclave | Google Fonts | 400, 500, 600, 700, 900 | Headings, body, navigation |

### Import Code
```html
<link href="https://fonts.googleapis.com/css2?family=Monoclave:wght@400;500;600;700;900&display=swap" rel="stylesheet">
```

### Removed Fonts
- ❌ Bebas Neue (replaced by Monoclave)
- ❌ Lesley script font (replaced by Monoclave italic)

---

## Colors

### Scotts Brand Palette
| Color Name | Hex | RGB | Usage |
|------------|-----|-----|-------|
| Scotts Green (Primary) | #028733 | rgb(2, 135, 51) | Header, buttons, primary sections |
| Dark Green | #014d20 | rgb(1, 77, 32) | Gradient start |
| Light Green | #10a34e | rgb(16, 163, 78) | Gradient end, accents, customer profile bg |
| Light Blue (Secondary) | #4495d2 | rgb(68, 149, 210) | Script accents, highlights |
| White | #ffffff | - | Backgrounds, text on dark |
| Black | #000000 | - | Body text |
| Light Gray | #f0f0f0 | - | Alt backgrounds |
| Medium Gray | #e0e0e0 | - | Borders |

---

## Receipt Examples

### Current
- ❌ **fred-meyer-receipt.jpg** - Ice cream grocery receipt (needs replacement)

### Needed
- [ ] Home Depot receipt showing:
  - Scotts Turf Builder WinterGuard ($42.99)
  - Scotts EZ Seed Dog Spot Repair ($19.49)
  - EdgeGuard Mini Spreader ($24.99)
  - Miracle-Gro competitor product ($28.99)
  - Black mulch, garden gloves, tools
  - Total: ~$137.42
  - Location: Holland, MI or similar
  - Date: March 2025 (spring season)

---

## Icons & Emojis Used

### Current Implementation
Site uses emoji icons (no image files needed):

| Section | Icons Used |
|---------|-----------|
| Why It Matters | 🏪 🌱 📈 |
| How It Works | 📸 🔍 🔄 |
| Receipt Demo | 📸 🗺️ 📦 🏪 💰 ✅ |
| Multiplier Effect | 🔄 💡 📏 📅 🌱 💎 |
| Data Insights | 👥 🗺️ 📅 🛒 💰 🎯 |
| Playbook | 🎯 📝 🌱 🏬 🍂 📸 |

### Optional Enhancement
Replace emojis with custom Scotts-branded SVG icons for:
- Lawn spreader
- Grass seed bag
- Fertilizer bag
- Home improvement store
- Homeowner/house

---

## Documentation Files

### Scotts-Specific Docs
1. ✅ **SCOTTS_BRAND_GUIDE.md** - Complete brand guidelines
2. ✅ **CONTENT_ADAPTATION_STRATEGY.md** - Adaptation planning
3. ✅ **TRANSFORMATION_SUMMARY.md** - Complete change log
4. ✅ **SCOTTS_ASSETS_INVENTORY.md** - This file

### Original Docs (Still Relevant)
1. README.md - General project info (needs minor updates)
2. GETTING_STARTED.md - Developer guide (still applicable)
3. font-demo.html - Typography demo (needs Monoclave update)

---

## JSON Data Examples

### Updated Product Data
```json
Products featured in Receipt Items tab:
- Scotts Turf Builder WinterGuard Fall Lawn Food 15M (SKU: 23005, $42.99)
- Scotts EZ Seed Dog Spot Repair 10lb (SKU: 17530, $19.49)
- Miracle-Gro All Purpose Plant Food (SKU: 1001502, $28.99) - competitor
- Black Mulch 2 Cu Ft (SKU: 44765500, $3.99 ea, qty 3)
```

### Updated Rewards Data
```json
Rewards featured in Rewards tab:
- $5 Off Scotts Product (500 pts, 1,847 redeemed)
- Free EdgeGuard Spreader (2,500 pts, 412 redeemed)
- Premium Lawn Care Kit (5,000 pts, 156 redeemed)
```

---

## Media Files Status

### Old Hudsonville Assets (To Remove)
- ❌ `assets/logos/hudsonville-logo-white.svg`
- ❌ `assets/logos/hudsonville-logo-navy.jpg`
- ❌ `assets/products/ice-cream-mackinac-island-fudge.png`
- ❌ `assets/products/ice-cream-bars.png`
- ❌ `assets/products/limited-edition-tropical-twist.png`
- ❌ `assets/products/new-flavors-mint-deer-traxx.png`
- ❌ `assets/products/extra-indulgent-pints.png`
- ❌ `assets/products/little-debbie-collaboration.png`
- ❌ `assets/receipt-example-fred-meyer.jpg`

### New Scotts Assets (Active)
- ✅ `assets/logos/scotts-logo-white.png`
- ✅ `assets/products/ez-seed-patch-repair.jpg`
- ✅ `assets/products/ez-seed-dog-spot.jpg`
- ✅ `assets/products/tall-fescue-grass-seed.jpg`

### Fonts (Keep)
- ✅ `assets/fonts/Lesley.woff` - No longer used in CSS, but file can remain

---

## Deployment Checklist

### Pre-Deployment
- [x] Update index.html
- [x] Download Scotts logo
- [x] Download product images
- [x] Update CSS colors
- [x] Update fonts
- [x] Test responsive design
- [ ] Optional: Replace receipt image
- [ ] Optional: Clean up old Hudsonville assets

### Deployment
- [ ] Deploy to Vercel
- [ ] Test all navigation links
- [ ] Test tab switching functionality
- [ ] Verify all images load
- [ ] Check mobile responsiveness
- [ ] Test cross-browser compatibility

### Post-Deployment
- [ ] Share URL with Perk team
- [ ] Share URL with Scotts prospects
- [ ] Gather feedback
- [ ] Make any refinements

---

## Asset Sources

### Scotts Official Resources
- **Website:** https://scotts.com
- **Logo CDN:** https://creatives.attn.tv/scotts/
- **Product Images:** Scotts.com product CDN (Demandware)

### Font Resources
- **Google Fonts:** https://fonts.google.com/specimen/Monoclave
- **Monoclave:** Open source, commercially licensed

### Brand Colors
Verified from Scotts.com website CSS:
- Primary green: `#028733`
- Font: Monoclave

---

## Future Asset Needs

### High Priority
1. **Home Depot/Lowe's Receipt** - Real receipt photo or high-quality mockup
2. **More Product Images** - Fertilizers, spreaders, pest control
3. **Lawn Transformation Photos** - Before/after examples

### Medium Priority
4. **Custom Icons** - SVG icons for lawn care vs emoji
5. **Scotts Green Logo** - Version for light backgrounds
6. **Video Content** - Lawn care tutorial clips

### Low Priority
7. **Animated Elements** - Subtle lawn growth animations
8. **Interactive Tools** - Lawn size calculator
9. **Seasonal Visuals** - Spring/summer/fall lawn images

---

## License & Usage Notes

### Scotts Brand Assets
- **Logo:** Used with permission for business pitch purposes
- **Product Images:** Publicly available from Scotts.com
- **Brand Colors:** Standard web colors, no trademark restrictions
- **Usage:** Business-to-business pitch presentation

### Fonts
- **Monoclave:** Open source, SIL Open Font License
- **Usage:** Unlimited commercial use permitted

### Platform
- **Perk:** Proprietary platform by Perk Studios
- **M&M'S Case Study:** Real client results, used with permission

---

*Assets inventory compiled: 2025-10-28*
*For: Scotts Lawn Care x Perk Loyalty Platform Pitch*
