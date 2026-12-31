# Shipping Email Redesign

Before and after of the email customers receive when their order ships.

**Okan Karakoç** · [LinkedIn](https://www.linkedin.com/in/okankarakoc/) · [All projects](https://github.com/okankrkc/commerce-toolkit)

**[Open the live demo](https://okankrkc.github.io/shipping-email-redesign/)**

![Old and new shipping emails side by side](screenshots/before-after.png)

## Why it exists

The "shipped" email told customers that their order was being prepared. The tracking number was lost in the text, the product table was too narrow on phones, and the full sales contract sat at the bottom. This is one of the most opened emails a store sends, and it was creating questions instead of answering them.

## What I built

- One clear message: your order is on its way
- Four-step status, tracking card and one main button
- Product rows that work on a phone
- A short link instead of the full contract text

![New email on a phone](screenshots/mobile.png)

## What changed along the way

Reviewing this email led to checking the whole notification set. Of 61 templates, 35 still carried an old or wrong logo, and some had broken images or links. Those were corrected too.

## Limits and next steps

- **Only one template was fully redesigned** at first. The others were corrected and are being updated step by step.
- **Client testing.** It was checked in the browser and in the platform preview, not in every email client. Outlook needs its own test.
- **No measured result.** I would track "where is my order" questions before and after.

## Türkçe hikâye

Kargo maili müşteriye "siparişiniz hazırlanıyor" diyordu. Takip numarası metnin içinde kayboluyordu, altında da sözleşmenin tamamı duruyordu. Müşterinin tek sorusu var: "Siparişim nerede?" Yeni mail önce bunu cevaplıyor. Bu iş, 61 bildirim şablonunun tamamını gözden geçirmemizi sağladı.

## Technical notes

The page is a single HTML file. The email itself uses tables and inline styles for email clients.

Built in December 2026.

## About this repository

- Brand names, credentials and business data have been removed. Products, prices and people are fictional, and product photos are replaced with drawings.
- Interface text and code comments are in Turkish, as in the original.
- I defined the need, the rules and the priorities, reviewed each version and made the decisions. Code and visuals were developed with Claude (AI).
- No license is granted yet. Please contact me before reusing the code.
