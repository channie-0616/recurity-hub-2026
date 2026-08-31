# Trung tâm bảo mật — Techcombank Mobile (Prototype)

Interactive UI prototype of a consolidated **Security Hub** for a Vietnamese mobile
banking app, entered from a mock app home screen. Single self-contained
`index.html` — no build step, no dependencies. Open it in a browser, or serve the
folder statically.

## Screens

| Screen | Nội dung |
|---|---|
| **Trang chủ** | Balance hero, quick actions, Dành cho bạn, **Security Hub widget**, Lời nhắc, Tiện ích, transaction history, tab bar |
| **Hub** | Security overview, quick stats, login-alert banner, 6 category cards |
| **Thiết bị & phiên đăng nhập** | 1-device policy, active device, flagged login, browser-login lock, device history |
| **Xác thực & sinh trắc học** | Face ID, PIN, password, VNeID; SBV-mandated locked controls |
| **Hạn mức & kiểm soát GD** | Daily transfer / ATM / online limits with usage bars |
| **Quản lý thẻ** | Card freeze, online / overseas / ATM toggles, second card |
| **Quyền riêng tư & dữ liệu** | Third-party app access with revoke, personalisation consent |
| **Cảnh báo & thông báo** | Push, SMS, new-device alerts, monthly email digest |

## Entry point

The Security Hub is reached from a single widget on the home screen, placed
directly under the **Dành cho bạn** banner. It carries the hub title, a one-line
summary, and an amber chip surfacing any unresolved alert
(*1 cảnh báo đăng nhập cần xử lý*). Resolving the alert inside the hub clears the
chip on the home widget too.

## Khoá đăng nhập trên trình duyệt

Controls how Internet Banking on the web can be logged into. Off by default.

| Toggle | Behaviour |
|---|---|
| **Off** | Web login is allowed, but every attempt must be confirmed from this app. Entering the correct password on a browser sends a push; the session opens only on **Duyệt đăng nhập**. *Xem thử thông báo duyệt* opens that approval sheet (browser, location, IP, time). |
| **On** | Web login is blocked outright. Every browser attempt is refused immediately even with the correct password, and no approval notification is sent. |

## Other working interactions

- Push / pop screen navigation with iOS-style slide transitions
- Handle the flagged login (**đổi thiết bị** or **báo cáo**) — clears the hub banner,
  the home widget chip, and flips the device status dot from amber to green
- Remove the active device
- Freeze a card — greys the card art and stamps **ĐÃ KHOÁ**
- Revoke a third-party app's access — row animates out
- Toggle switches; controls locked by SBV regulation stay locked
- Toast confirmations, and the one-device-policy info sheet

## Notes

Design mockup for product/BA work — not a real banking client. All data is
fictional, nothing is submitted anywhere, and no credentials are collected.
Requires network access for Google Fonts (Inter); it degrades to system
sans-serif offline.
