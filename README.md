<div align="center">

<img src="images/banner.png" width="100%" alt="صافي (PureScan), by Aseel Alaqail">

### Point your camera at a product. Know if it suits you.

صوّر أي منتج، واعرف إذا يناسبك

An Arabic-first iPhone app that reads food and skincare labels, checks every ingredient against what *you* avoid, and explains the answer in plain words.

**[Download on the App Store](https://apps.apple.com/app/id6843918121)**

Designed and built by **Aseel Alaqail**

</div>

<br>

<p align="center">
  <img src="images/onboarding.png" width="24%" alt="Welcome screen: photograph any product and see if it suits you">
  <img src="images/scanner.png" width="24%" alt="Reading a label and matching it with your filters">
  <img src="images/result.png" width="24%" alt="Result: 26 out of 100, best avoided, with the reasons">
  <img src="images/compare.png" width="24%" alt="Two products compared side by side">
</p>

## The problem

You're in the supermarket holding a yogurt cup, and you want one answer: should I buy this or not?

The label gives you a long list of chemical names and E-numbers, often only in English. If you have a food allergy, IBS, or you eat halal, you end up searching ingredient by ingredient in the aisle. A single generic health score doesn't help much either, because it doesn't know who is reading the label.

## What it does

- **Scan.** Read a barcode, or photograph the label or the front of the pack.
- **Get a personal answer.** A score out of 100, a clear verdict, and a short reason for each flagged ingredient, based on your own filters: halal and additives, hidden sugar, gut comfort, clear skin, seed oils, and 14 allergens including favism (G6PD), plus any you type yourself.
- **Compare.** Collect up to 12 products in one go, then see them ranked from best to worst for you.
- **Eat.** Tick what's in your fridge, or photograph it, and get a meal that respects your filters. In Ramadan, the page switches to suhoor and iftar.
- **Care.** Describe your skin and get a morning and evening routine. The same profile is used when you scan a skincare product.
- **Keep track.** Shopping list, scan history, an offline additives dictionary, shareable result cards, and a PDF summary to take to your doctor.

<p align="center">
  <img src="images/meals.png" width="24%" alt="Meal ideas from what is in the kitchen">
  <img src="images/care.png" width="24%" alt="Skin type and concerns for a care routine">
  <img src="images/shopping-list.png" width="24%" alt="Shopping list">
  <img src="images/your-numbers.png" width="24%" alt="Your numbers: what your scans add up to">
</p>

## Design decisions

**Arabic came first.** Every screen was designed right to left, then adapted to English. Some built-in iOS controls don't follow the app's direction by themselves, so the app sets it where needed.

**Never colour alone.** Each verdict is shown with a colour, a shape and a word, so it still reads for someone who is colour-blind.

**Calm, not clinical.** Warm ivory and brown, soft weights and generous spacing. Health apps often look like a pharmacy; this one should feel like a friend who reads labels well.

**Made for one hand in a shop.** The camera is the first thing you see, and the answer comes before the details. Text grows with the size set on the phone.

<p align="center">
  <img src="images/result-dark.png" width="24%" alt="The result screen in dark mode">
  <img src="images/result-en.png" width="24%" alt="The result screen in English">
  <img src="images/meals-en.png" width="24%" alt="The meals screen in English">
  <img src="images/care-en.png" width="24%" alt="The care screen in English">
</p>
<p align="center"><sub>Dark mode and English. Screenshots use sample products and show the latest design, so the App Store version may look slightly different.</sub></p>

## Under the hood

**The verdict can't be softer than the worst ingredient.** The score is capped to match. Allergens get a second check on the phone, separate from the AI.

**A barcode is looked up in several places.** First the app's own product store, then open food databases. If none has the ingredients, AI researches the web, and the app tells the user to check that answer against the label.

**Built to be private.** No account needed. Scan history stays on the phone. Photos are sent for analysis only after the user agrees, and usage analytics never include health filters, photos or product names.

```mermaid
flowchart LR
    A["iPhone app"] -->|barcode or photo| B["Server"]
    B --> C[("Product store")]
    B --> D["Open food databases"]
    B --> E["AI label reading"]
```

| Area | Built with |
|---|---|
| iPhone app | Swift, SwiftUI, SwiftData, AVFoundation, WidgetKit, App Intents (iOS 17+) |
| On-device AI | Apple Foundation Models for meal ideas, where the phone supports it |
| Payments and security | StoreKit 2, App Attest, Sign in with Apple |
| Server | Cloudflare Workers |
| AI | Google Gemini |

<div dir="rtl">

## بالعربي

واقف في السوبرماركت وبيدك علبة زبادي، وتبي جواب واحد: آخذها أو لا؟

صافي يقرأ الملصق عنك، ويقارن المكونات باللي أنت تتجنبه، ويعطيك الجواب مع السبب بكلام بسيط. يناسب اللي عنده حساسية أو قولون، واللي يهمه الحلال، واللي يبي يعرف وش داخل منتجات بشرته.

صممته بالعربي من البداية، وبعدها جاء الإنجليزي.

**[حمّله من App Store](https://apps.apple.com/app/id6843918121)**

</div>

---

<sub>This page presents the project. The source code is private.</sub>

<sub>PureScan gives general guidance based on ingredient lists. It is not medical advice and does not replace a doctor or dietitian.</sub>

<sub>© 2026 Aseel Alaqail. All rights reserved. Please don't reuse the images or design without permission.</sub>
