# Trung tâm bảo mật — Techcombank Mobile (Prototype)

Interactive UI prototype of a consolidated **Security Hub** for a Vietnamese mobile
banking app. Single self-contained `index.html` — no build step, no dependencies.
Open it in a browser, or serve the folder statically.

## What it covers

| Screen | Nội dung |
|---|---|
| **Hub** | Security overview, quick stats, login-alert banner, 6 category cards |
| **Thiết bị & phiên đăng nhập** | 1-device policy, active device, flagged login, **browser-login lock**, device history |
| **Xác thực & sinh trắc học** | Face ID, PIN, password, VNeID; SBV-mandated locked controls |
| **Hạn mức & kiểm soát GD** | Daily transfer / ATM / online limits with usage bars |
| **Quản lý thẻ** | Card freeze, online / overseas / ATM toggles, second card |
| **Quyền riêng tư & dữ liệu** | Third-party app access with revoke, personalisation consent |
| **Cảnh báo & thông báo** | Push, SMS, new-device alerts, monthly email digest |

## Working interactions

- Push / pop screen navigation with iOS-style slide transitions
- **Khoá đăng nhập trên trình duyệt** — opt-in lock on Internet Banking web login.
  Off by default. Turning it on gates every browser login behind an in-app
  approval; "Xem thử thông báo duyệt" opens the approval sheet (browser, location,
  IP, time) with **Duyệt đăng nhập** / **Từ chối**
- Handle the flagged login (**đổi thiết bị** or **báo cáo**) — clears the hub banner
  and flips the device status dot from amber to green
- Remove the active device
- Freeze a card — greys the card art and stamps **ĐÃ KHOÁ**
- Revoke a third-party app's access — row animates out
- Toggle switches; controls locked by SBV regulation stay locked
- Toast confirmations, and the one-device-policy info sheet

## Notes

Design mockup for product/BA work — not a real banking client. All data is
fictional, nothing is submitted anywhere, and no credentials are collected.
Requires network access for the Google Fonts (Sora + Inter); it degrades to
system sans-serif offline.
