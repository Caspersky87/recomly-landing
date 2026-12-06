# recomly-landing
Recomly landing page

## Store links

- App Store: https://apps.apple.com/app/id6772970281
- Google Play: https://play.google.com/store/apps/details?id=com.recomly.app

## `/download` (QR code target)

Sends phones to their store; other devices see both store buttons.

- `vercel.json` redirects iPhone and Android (except Huawei) on the server.
- The script in `download.html` catches iPads, which send a Mac user agent.

## `/business/download` (Recomly Business QR code target)

Redirects every device to the waiter panel, `https://business.recomly.app`. Recomly Business left the stores on 2026-12-04 and the waiter panel PWA is the main waiter client. The printed QR code points to `https://recomly.app/business/download?utm_source=qr`, so this path must never change. `business/qr-download.svg` is that code.

## Homepage

Store buttons in the hero and the download section. Phones see only their store; desktop sees both plus `qr-download.svg` (points to `https://recomly.app/download`).

## `/v/<code>` (old guest visit link)

Redirects every device to the waiter panel, `https://business.recomly.app/v/<code>`, which starts the visit. Guest QR codes link to the panel directly (REC-400), so this is only a fallback for old links. Recomly Business no longer claims these links: the files in `.well-known/` list only the guest app. The page never redeems the code.
