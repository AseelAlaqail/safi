<div align="center">

<img src="images/banner.png" width="100%" alt="صافي (PureScan), by Aseel Alaqail">

# PureScan · صافي

An iPhone application that analyses food and personal care labels and assesses each ingredient against the individual requirements of the person reading them.

**[Available on the App Store](https://apps.apple.com/app/id6843918121)**

Design and development: **Aseel Alaqail**

</div>

<br>

<p align="center">
  <img src="images/store-scan.webp" width="32%" alt="Product capture: a product photographed in a supermarket">
  <img src="images/store-report.webp" width="32%" alt="Product report: a score out of 100, a verdict and the sources used">
  <img src="images/store-compare.webp" width="32%" alt="Comparison: two products assessed side by side">
</p>
<p align="center">
  <img src="images/store-allergens.webp" width="32%" alt="Allergen selection: 14 built-in allergens and custom entries">
  <img src="images/store-care.webp" width="32%" alt="Personal care: a routine based on skin type">
</p>

## Overview

Ingredient lists are difficult to interpret at the point of purchase. They rely on chemical names and additive codes, and are frequently printed in a language other than the reader's own. General health ratings do not resolve this, because they do not account for the allergies, dietary requirements or skin type of the individual.

PureScan reads the label, evaluates every ingredient against a personal profile, and returns a score, a verdict and the reason for each concern. The application was designed in Arabic first and is fully available in English.

<img src="images/diagram-figures.png" width="100%" alt="More than 23,000 lines of Swift, more than 4,700 lines of server code, 665 automated checks, 14 built-in allergens and 2 languages">

## Capabilities

| Capability | Description |
|---|---|
| Product analysis | Barcode, ingredient label or front-of-pack photograph |
| Personal filters | Halal and additives, hidden sugars, digestive comfort, skin clarity, seed oils and food allergies |
| Allergens | 14 built-in allergens, including favism (G6PD deficiency), and custom entries |
| Comparison | Ranks several products according to the user's profile |
| Meal suggestions | Based on available ingredients, with suhoor and iftar during Ramadan |
| Personal care | Routines based on skin type, with rules separate from those applied to food |
| Records | Scan history, shopping list and a PDF summary for a physician |

## System architecture

The system comprises a native iPhone application, an edge server, and external data and AI services. Responsibility is divided deliberately: the server controls access and data quality, while the final safety rules run on the device.

<img src="images/diagram-architecture.png" width="100%" alt="System architecture: the iPhone application sends signed requests to an edge server, which connects to the AI model, food databases, product store and statistics store">

## Analysis pipeline

No single database covers the products sold in the region. A barcode is therefore resolved through five sources in sequence, within a fixed time budget. When a photograph shows only the front of a package, the system identifies the product and retrieves its published ingredients, then discloses the source to the user.

<img src="images/diagram-pipeline.png" width="100%" alt="Analysis pipeline: barcode and photograph routes both lead to an ingredient list, which passes through four checks on the phone before a verdict is shown">

## Safety logic

AI output is not treated as a final answer. After each analysis, the application searches the ingredient list with its own Arabic and English allergen lists. This check can add or strengthen a warning, but it can never remove one. The severity rule then limits the score.

<img src="images/diagram-verdict.png" width="100%" alt="The severity rule: score bands and four worked examples showing how the most serious ingredient limits the final score">

## Request integrity

AI requests carry a cost and are therefore protected against misuse. Each request is authenticated and validated before the AI service is contacted, and usage is confirmed only after a complete answer has been produced.

<img src="images/diagram-request.png" width="100%" alt="Lifecycle of an AI request: four checks before the AI is called, and the allowance returned if the service or the answer fails">

## Data verification

Users can contribute products that are absent from public databases. Because an incorrect ingredient list could present a risk to a person with an allergy, contributed data is subject to independent confirmation.

<img src="images/diagram-data-trust.png" width="100%" alt="Data verification: a contributed list is saved as unverified, confirmed by another device, held as a candidate if it conflicts, or marked as disputed after reports">

## Design principles

- **Arabic first.** Layouts were composed right to left and then adapted to English.
- **Accessible verdicts.** Each verdict combines colour, shape and text, so that meaning never depends on colour alone.
- **Clarity at the point of purchase.** The verdict precedes the detail, and text follows the size selected on the device.
- **Restraint.** A warm, neutral palette and generous spacing replace conventional medical imagery.

## Privacy

- An account is not required.
- Scan history is stored on the device.
- Photographs are sent for analysis only after consent has been given.
- Usage analytics exclude health filters, photographs and product names.

## Technology

| Area | Technology |
|---|---|
| Application | Swift, SwiftUI, SwiftData, AVFoundation, WidgetKit, App Intents (iOS 17 and later) |
| On-device AI | Apple Foundation Models, on supported devices |
| Commerce and security | StoreKit 2, App Attest, DeviceCheck, Sign in with Apple |
| Server | Cloudflare Workers, Workers KV, Durable Objects |
| Cloud AI | Google Gemini |
| Product data | Open Food Facts family, USDA FoodData Central |

<div dir="rtl">

## نبذة بالعربية

صافي تطبيق لأجهزة iPhone يحلّل ملصقات المنتجات الغذائية ومنتجات العناية الشخصية، ويقيّم كل مكوّن وفق احتياجات المستخدم، كالحساسية الغذائية ومتطلبات الحلال وراحة الجهاز الهضمي ونوع البشرة. ويعرض التطبيق درجة من 100 وحكمًا واضحًا وسببًا لكل تنبيه.

يتكوّن النظام من تطبيق أصلي وخادم سحابي ومصادر بيانات متعددة. ولا يُعتمد ناتج الذكاء الاصطناعي بوصفه حكمًا نهائيًا، إذ تخضع كل نتيجة لفحص مستقل لمسببات الحساسية على الجهاز، ولقاعدة تمنع أن يكون الحكم أخف من أخطر مكوّن رُصد في المنتج.

صُمّم التطبيق بالعربية أولًا، وهو متاح بالكامل باللغة الإنجليزية.

**[متاح على App Store](https://apps.apple.com/app/id6843918121)**

</div>

---

<sub>This repository presents the project. The source code is private.</sub>

<sub>PureScan provides general guidance based on ingredient lists. It does not constitute medical advice and does not replace consultation with a physician or dietitian.</sub>

<sub>Product names and trademarks shown in the images belong to their respective owners and do not imply endorsement.</sub>

<sub>© 2026 Aseel Alaqail. All rights reserved. The images and design may not be reused without permission.</sub>
