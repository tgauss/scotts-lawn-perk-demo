# Content Adaptation Strategy: Hudsonville → Scotts
*Perk Loyalty Platform Pitch Site*

## Overview
This document outlines the strategy for adapting the Hudsonville Ice Cream pitch site to Scotts Lawn Care, maintaining the same site structure while replacing all brand-specific content, imagery, and messaging.

---

## Section-by-Section Adaptation

### 1. Header / Navigation

**Hudsonville:**
- Hudsonville white logo
- Navigation: How It Works, The Data, Insights, Playbook, Contact

**Scotts:**
- Scotts white logo (downloaded)
- Navigation: Same structure (universal for Perk platform)
- Background: Navy (#102250) → Scotts Green (#028733)

---

### 2. Hero Section

**Hudsonville:**
- Headline: "EVERY Scoop EVERY STORE EVERY INSIGHT"
- Script accent: "Scoop"
- Stats: 100% Omnichannel, $1.6M+ Revenue, SKU Intelligence, 2.8s OCR

**Scotts:**
- **Headline:** "EVERY Application EVERY RETAILER EVERY INSIGHT"
- **Script accent:** "Application" (or "Lawn" alternative)
- **Stats:**
  - 100% Omnichannel Tracking
  - Track Across 1,700+ Retailers
  - SKU-Level Intelligence
  - 2.8s OCR Processing
- **Gradient:** Navy-to-light-blue → Scotts green gradient

**Alternative Headlines:**
- "EVERY Lawn EVERY SEASON EVERY INSIGHT"
- "EVERY Product EVERY PURCHASE EVERY INSIGHT"

---

### 3. Why It Matters

**Hudsonville Context:**
- Track ice cream purchases across grocery stores
- Understand flavor preferences
- Measure program ROI

**Scotts Context:**
- **Card 1:** "Track Where They Shop"
  - Home Depot, Lowe's, Ace Hardware, local garden centers
  - Capture purchases Scotts can't see through traditional channels

- **Card 2:** "Understand The Complete Lawn Journey"
  - Which products: Fertilizer, seed, pest control, tools
  - When: Seasonal purchase patterns
  - Cross-category behavior: Mulch, soil, outdoor living

- **Card 3:** "Measure True Program Impact"
  - Receipt-driven attribution
  - Track loyalty program ROI
  - Identify high-value homeowners

---

### 4. How It Works

**Keeps Same 3-Step Process:**
1. **Snap** - Homeowners photograph receipts
2. **Scan** - OCR captures all products (Scotts + competitors)
3. **Sync** - Data flows to Perk API

**No changes needed** (process is universal)

---

### 5. Receipt OCR Demo Section

**Hudsonville:**
- Fred Meyer grocery receipt
- Ice cream products highlighted

**Scotts:**
- **Receipt:** Home Depot or Lowe's receipt showing:
  - Scotts Turf Builder WinterGuard Fall Lawn Food
  - Scotts EZ Seed Patch & Repair
  - Scotts EdgeGuard Spreader
  - Competitor products (Miracle-Gro, Pennington seeds)
  - Garden tools, mulch, other items

**Receipt Example Line Items (Mock Data):**
```
HOME DEPOT - Store #4582
Date: 03/15/2025

SCOTTS TURF BUILDER 15000SF    $42.99
SCOTTS EZ SEED DOG SPOT 10LB   $19.49
MIRACLE-GRO ALL PURPOSE         $28.99
BLACK MULCH 2 CU FT (x3)       $11.97
GARDEN GLOVES                   $8.99
EDGEGUARD MINI SPREADER        $24.99
```

**"Every Receipt Tells a Story" - 6 Data Points:**
1. **Retailer Detected** → Home Depot Store #4582
2. **Date & Time** → Seasonal purchase timing
3. **21 Products Scanned** → Complete basket context
4. **Scotts Products** → Your brand + competitors
5. **Basket Total** → $137.42 transaction value
6. **Location Verified** → ZIP 49426 (Holland, MI)

**"The Multiplier Effect" - 6 Insights:**
1. **Cross-Shopping Behavior** → Buying Scotts + Miracle-Gro
2. **Project Scope** → Mulch purchase = large lawn project
3. **Tool Ownership** → EdgeGuard spreader = engaged homeowner
4. **Seasonal Timing** → Spring fertilizing (March purchase)
5. **Lawn Size Estimation** → 15,000 sq ft coverage product
6. **Lifetime Value Signal** → $137 basket = premium customer

---

### 6. Customer Profile Section

**Hudsonville:**
- Customer: "Taylor G." - Ice cream enthusiast
- Tier: "Chocolate Champ"
- Products: Ice cream flavors

**Scotts:**
- **Customer:** "Mike R." (homeowner persona)
- **Location:** "Grand Rapids, MI"
- **Member Since:** March 2024
- **Current Tier:** "LAWN MASTER" (or "GREEN CHAMPION")

**Stats Grid:**
- Points Earned: 18,450 (higher than ice cream - lawn products cost more)
- Points Balance: 4,250
- Total Spend: $843 (annual lawn care budget)
- Eligible Spend: $687 (Scotts-specific purchases)

**Purchase Behavior:**
- Avg Order Value: $67
- Purchase Frequency: Every 6-8 weeks (seasonal)
- Preferred Retailer: Home Depot (68%), Lowe's (32%)
- Top Categories: Fertilizer, Grass Seed, Weed Control

**Engagement Activity:**
- Receipts Submitted: 12
- Quizzes Completed: 4 (Lawn Care IQ Quiz, Grass Type Quiz)
- Rewards Claimed: 6
- Referrals: 2 neighbors

**Activity Mix:**
- Spring: Heavy fertilizer purchases
- Summer: Weed control, pest products
- Fall: Seeding, winterguard products
- Year-Round: Engaged with content

**Loyalty Insights:**
- **Property Profile:** 12,000 sq ft lawn, sun/shade mix
- **Grass Type:** Tall Fescue blend
- **Key Challenges:** Dog spots, crabgrass control
- **Purchase Triggers:** Seasonal emails, weather-based notifications
- **Competitor Switching:** Switched from Miracle-Gro after joining program

---

### 7. Activity Ledger

**Hudsonville Activities:**
- Receipt: Meijer (ice cream)
- Quiz: Flavor preference
- Reward: Free pint coupon

**Scotts Activities:**
- Receipt submissions from Home Depot, Lowe's, Ace Hardware
- Quiz completions: "What's Your Lawn Type?", "Weed Identification Challenge"
- Reward claims: $5 off next purchase, free spreader with purchase
- Mission completions: "Spring Lawn Prep Checklist", "Fall Seeding Challenge"
- Content engagement: Watched "How to Overseed" video

**Sample Timeline (31+ activities):**
```
Mar 15, 2025 - Receipt: Home Depot - $137.42 (Turf Builder, EZ Seed)
Mar 18, 2025 - Quiz: "Identify Your Grass Type" - Earned 100 pts
Mar 22, 2025 - Reward Claimed: $5 Off Next Purchase
Apr 3, 2025 - Receipt: Lowe's - $89.99 (Weed & Feed, Mulch)
Apr 10, 2025 - Mission: Spring Lawn Prep - Completed 4/4 steps
```

---

### 8. Data API Section (Tabbed Interface)

**Tab 1: Receipt Summary**
- Retailer: Home Depot Store #4582
- Date: 03/15/2025
- Total: $137.42
- Items: 6
- Scotts Products: 3
- Location: Holland, MI 49426

**Tab 2: Receipt Items**
```json
{
  "line_items": [
    {
      "description": "SCOTTS TURF BUILDER WINTERGUARD 15M",
      "brand": "Scotts",
      "category": "Fertilizer",
      "sku": "23005",
      "quantity": 1,
      "unit_price": 42.99,
      "total_price": 42.99,
      "eligible": true,
      "coverage": "15000 sq ft",
      "season": "Fall"
    },
    {
      "description": "SCOTTS EZ SEED DOG SPOT REPAIR 10LB",
      "brand": "Scotts",
      "category": "Grass Seed",
      "sku": "17530",
      "quantity": 1,
      "unit_price": 19.49,
      "eligible": true
    },
    {
      "description": "MIRACLE-GRO ALL PURPOSE PLANT FOOD",
      "brand": "Miracle-Gro",
      "category": "Fertilizer",
      "sku": "1001502",
      "quantity": 1,
      "unit_price": 28.99,
      "eligible": false,
      "competitor": true
    }
  ]
}
```

**Tab 3: Participant Actions**
- Receipt submissions
- Quiz completions
- Reward redemptions
- Mission progress
- Video views
- Referral activity

**Tab 4: Rewards Catalog**
```json
{
  "rewards": [
    {
      "reward_id": "SCT001",
      "name": "$5 Off Next Scotts Purchase",
      "cost_points": 500,
      "type": "discount",
      "redemption_count": 1847
    },
    {
      "reward_id": "SCT002",
      "name": "Free EdgeGuard Mini Spreader",
      "cost_points": 2500,
      "type": "product",
      "redemption_count": 412
    }
  ]
}
```

---

### 9. What Scotts Will Learn Section

**Hudsonville Insights → Scotts Insights:**

1. **Who Your Customers Are**
   - Homeowner demographics
   - Lawn size and property type
   - Engagement level (DIY vs. service users)

2. **Where They Shop**
   - Home Depot vs. Lowe's vs. local
   - Online vs. in-store
   - Competitive retailer tracking

3. **How Often They Buy**
   - Seasonal purchase patterns
   - Purchase frequency (Spring, Summer, Fall)
   - Product replenishment cycles

4. **What They Buy**
   - Product mix: Fertilizer, seed, weed control
   - Scotts vs. competitor brands
   - Cross-category purchases (tools, mulch, outdoor)
   - Basket composition

5. **Program Value**
   - Revenue attribution
   - Loyalty lift (program members vs. non-members)
   - Customer lifetime value

6. **What Drives Purchase**
   - Seasonal triggers
   - Weather-based patterns
   - Content engagement correlation
   - Promotional response

---

### 10. Activation Playbook Section

**Hudsonville Campaigns → Scotts Campaigns:**

1. **"Complete Your Lawn" Challenge**
   - **Mechanic:** Submit receipts showing fertilizer + seed + weed control
   - **Reward:** Bonus points + free spreader
   - **Data Outcome:** Cross-category purchase lift, basket size increase

2. **Lawn Care IQ Quiz**
   - **Mechanic:** Answer questions about grass type, lawn challenges, seasonal care
   - **Reward:** Personalized lawn care plan + points
   - **Data Outcome:** Zero-party data, product recommendations, customer segmentation

3. **Dog Owner Discovery Path**
   - **Mechanic:** Special missions for pet owners (Dog Spot Repair trial)
   - **Reward:** Pet-safe product samples
   - **Data Outcome:** Niche segment identification, targeted product development

4. **Retailer Missions**
   - **Mechanic:** "Shop Home Depot 3x this season"
   - **Reward:** Exclusive retailer-co-op bonus
   - **Data Outcome:** Retailer partnership data, channel preference mapping

5. **Seasonal Push: "Spring Green-Up Challenge"**
   - **Mechanic:** Submit receipts March-May showing spring products
   - **Reward:** Sweepstakes entry for lawn makeover
   - **Data Outcome:** Seasonal demand forecasting, early-season engagement

6. **UGC Moments: "Lawn Transformation Tuesday"**
   - **Mechanic:** Upload before/after lawn photos
   - **Reward:** Social feature + bonus points
   - **Data Outcome:** Visual proof of product efficacy, social amplification

---

### 11. Product Grid Section

**Hudsonville:**
- 3 ice cream product images

**Scotts:**
- 3 lawn care product images (already downloaded):
  1. **EZ Seed Patch & Repair** - ez-seed-patch-repair.jpg
  2. **EZ Seed Dog Spot Repair** - ez-seed-dog-spot.jpg
  3. **O.M. Scott & Sons Tall Fescue** - tall-fescue-grass-seed.jpg

**Product Captions:**
1. "Premium Grass Seed" - EZ Seed Technology
2. "Specialty Solutions" - Dog Spot Repair
3. "Heritage Quality" - O.M. Scott & Sons Natural Line

---

### 12. M&M'S Case Study Section

**Keep Structure, Update Context:**

This section stays largely the same as it provides social proof from another Perk client. The results are universal:
- 8× more spent per engaged member
- 2× higher activity with gamification
- +273% campaign action lift
- $1.6M+ revenue impact

**Minor Update:**
- Intro text: "See How Mars Wrigley's M&M'S Fun Club Used Perk to Drive $1.6M+ in Revenue"
- Keep all metrics (they're proof points for Scotts)

**Closing CTA Update:**
- "Ready to Drive Similar Results for Scotts?"

---

### 13. Final CTA Section

**Hudsonville:**
- "READY TO BUILD A Real LOYALTY PROGRAM?"

**Scotts:**
- "READY TO BUILD A **Real** LAWN LOYALTY PROGRAM?"
- Or: "READY TO **Grow** A REAL LOYALTY PROGRAM?"

**Buttons:**
- "Schedule a Demo" (same mailto link format)
- "Explore The Data" (same anchor link)

---

### 14. Footer

**Column 1: Brand**
- Scotts logo + tagline
- Tagline: "America's Lawn Care Leader" or "150 Years of Lawn Care Expertise"

**Column 2: Perk Platform**
- Same description (universal)

**Column 3: Platform Capabilities**
- Same list (universal)

**Column 4: Contact**
- Same contact info (Perk team, not Scotts)

---

## Content Tone Adjustments

### Hudsonville Tone:
- Fun, indulgent, celebratory
- "Sweet", "scoop", "flavor"
- Ice cream enthusiasm

### Scotts Tone:
- Motivational, aspirational, practical
- "Lawn", "green", "grow", "thrive"
- Lawn care pride and expertise
- References to seasonal timing
- DIY homeowner empowerment

### Word Swaps:
| Hudsonville | Scotts |
|-------------|--------|
| Scoop | Application / Lawn |
| Flavor | Product / Formulation |
| Sweet | Green / Healthy |
| Treats | Solutions |
| Indulgence | Results |
| Grocery stores | Home improvement retailers |
| Snacking | Lawn care |
| Dessert | Outdoor living |

---

## Receipt Example Requirements

Need to create or find a realistic Home Depot/Lowe's receipt showing:
- **Retailer header** with store number
- **Date and time**
- **Multiple Scotts products:**
  - Turf Builder WinterGuard ($42.99)
  - EZ Seed Dog Spot Repair ($19.49)
  - EdgeGuard Spreader ($24.99)
- **Competitor products:**
  - Miracle-Gro All Purpose ($28.99)
- **Related items:**
  - Black mulch, garden gloves, tools
- **Total:** ~$137.42
- **Payment method:** Credit card
- **Store location:** Holland, MI or similar

**Options:**
1. Use existing receipt-example-fred-meyer.jpg and Photoshop to show Home Depot
2. Create mock receipt using HTML/CSS
3. Find stock receipt image and overlay products
4. Ask user if they have a real Home Depot receipt to scan

---

## Color/Design Updates Summary

1. **Primary Color Change:**
   - Navy #102250 → Scotts Green #028733
   - Apply to: Header, buttons, section backgrounds, borders

2. **Accent Color:**
   - Light Blue #4495d2 → Keep OR use lighter green #10a34e
   - Apply to: Hover states, highlights, script accents

3. **Typography:**
   - Bebas Neue → Monoclave
   - Lesley script → Monoclave (bold italic for emphasis)
   - Update Google Fonts import

4. **Logo Replacement:**
   - Hudsonville logos → Scotts logo (white version for header)

---

## Next Steps Checklist

- [x] Brand analysis complete
- [x] Assets downloaded (logo + 3 products)
- [x] Content strategy documented
- [ ] Update CSS color variables
- [ ] Replace logo references
- [ ] Update typography/fonts
- [ ] Rewrite hero section
- [ ] Adapt all section content
- [ ] Replace product images
- [ ] Create/find receipt example
- [ ] Update customer profile data
- [ ] Rewrite activity ledger
- [ ] Update API examples
- [ ] Adapt playbook campaigns
- [ ] Test responsive design
- [ ] Final review and polish

---

*Document created: 2025-10-28*
