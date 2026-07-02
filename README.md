<p align="center">
  <h1 align="center">mama-food-safety</h1>
  <h3 align="center"><em>Scan any product. Get a safety grade. Find clean alternatives.</em></h3>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL-3.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/cost-Free_Forever-green" alt="Free">
  <img src="https://img.shields.io/badge/status-Active-brightgreen" alt="Active">
  <a href="https://mama.oliwoods.ai"><img src="https://img.shields.io/badge/Built_with-MAMA-8b5cf6" alt="Built with MAMA"></a>
  <a href="https://mama.oliwoods.ai/foundation"><img src="https://img.shields.io/badge/OliWoods-Foundation-10b981" alt="OliWoods Foundation"></a>
</p>

---

> *"The US permits over 10,000 food additives. The EU bans more than 1,300 of them. Americans eating the standard diet have no way to know the difference at the grocery store."*
> — **Environmental Working Group Food Scores, 2023** | 57% of American calories come from ultra-processed food. 74% of packaged products contain added sugar.

---

## Why This Exists

Food labels are a legal requirement — not a consumer tool. The result is a system that hides risk behind fine print, chemical synonyms, and portion tricks.

- **10,000+ food additives** are permitted in the US food supply; the EU bans over 1,300 of them — EWG 2023
- **74% of packaged foods** contain added sugar, often listed under 56 different ingredient names — UCSF SugarScience
- **Undisclosed allergens** cause 30,000 emergency room visits and 150–200 deaths per year — FARE 2022
- **Low-income households** spend 36% of their food budget on ultra-processed items due to price and access gaps — USDA ERS 2022
- The FDA's GRAS loophole allows companies to self-certify new ingredients with **no mandatory FDA review** — NRDC 2023

**We built this because reading a food label shouldn't require a biochemistry degree.**

---

## System Architecture

```mermaid
flowchart TD
    A([User Scans Barcode\nor Types Product Name]) --> B{Lookup Engine\nUSDA FoodData · Open Food Facts}
    B --> C[Ingredient Analyzer\nAdditives · Allergens · Hidden sugars]
    B --> D[Nutrition Scorer\nNutriScore · NOVA processing level]
    C --> E[Risk Flagging Agent\nEU ban list · FDA alerts · EWG database]
    D --> F[Safety Grade A–F]
    E --> F
    F --> G{User Profile\nDiet · Allergies · Health conditions}
    G --> H[Personalized Alerts\nGluten · Nuts · HFCS · Dye flags]
    G --> I[Clean Alternatives\nSame category, better grade]
    F --> J[(Supabase\nProduct Cache)]
    J --> K[Trend Analytics\nMost-scanned risky products]

    style A fill:#059669,color:#fff
    style B fill:#065f46,color:#fff
    style F fill:#047857,color:#fff
    style J fill:#064e3b,color:#fff
```

---

## Features

| Feature | What It Does | Data Source |
|---|---|---|
| **Barcode Scanner** | Instant UPC/EAN lookup — works offline with local cache | USDA FoodData Central, Open Food Facts |
| **Ingredient Analyzer** | Flags additives, hidden allergens, artificial dyes, HFCS | EWG Food Scores, FDA CFSAN |
| **Nutrition Scorer** | NutriScore A–E + NOVA ultra-processing classification (1–4) | PAHO/WHO NutriScore, Montignac NOVA |
| **EU vs US Comparison** | Highlights ingredients banned in EU but legal in the US | EU Regulation (EC) No 1333/2008 |
| **FDA Recall Alerts** | Real-time push notifications when a scanned product is recalled | FDA RSS recall feed |
| **Clean Alternatives** | Suggests better-graded products in the same category and price range | Open Food Facts + crowdsourced |
| **Diet Profiles** | Customizable flags for vegan, keto, diabetic, gluten-free, and more | User-defined + USDA definitions |

### Platform Capabilities
- **Offline-First** — full barcode lookup without internet via local cached database
- **15+ Languages** — ingredient names translated and explained in plain language
- **Privacy-First** — no dietary data sold, no ad targeting, ever

---

## Quick Start

```bash
git clone https://github.com/OliWoods-Org/mama-food-safety.git
cd mama-food-safety
npm install
npm run dev
```

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Validation:** Zod schemas
- **Database:** Supabase (PostgreSQL) + local SQLite cache
- **AI:** Claude API / local LLM (ingredient explanation layer)
- **Data:** Open Food Facts API, USDA FoodData Central API
- **Alerts:** Twilio (SMS/WhatsApp), Resend (email)

---

## Research & Citations

- Environmental Working Group. (2023). *EWG's Food Scores Database*. ewg.org/foodscores
- UCSF SugarScience. (2023). *Hidden in Plain Sight*. sugarscience.ucsf.edu
- Food Allergy Research & Education (FARE). (2022). *Facts and Statistics*. foodallergy.org
- USDA Economic Research Service. (2022). *Food Expenditures and Diet Quality Among Low-Income Americans*.
- Natural Resources Defense Council. (2023). *Generally Recognized as Secret: Chemicals Added to Food in the United States*.
- Monteiro, C.A. et al. (2019). Ultra-processed foods: what they are and how to identify them. *Public Health Nutrition*, 22(5), 936–941.

---

## Contributing

We welcome contributions. This is open source because we believe in community-driven solutions.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/your-feature`)
3. Commit your changes
4. Push and open a PR

## License

AGPL-3.0 — Free to use, modify, and distribute.

---

<p align="center">
  <strong>Built by the <a href="https://oliwoods.ai">OliWoods Foundation</a></strong><br>
  <em>Free forever. Open source. Because knowing what you eat shouldn't be a privilege.</em>
</p>
