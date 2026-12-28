# Prompt — Techcombank Mobile "Trung tâm bảo mật" prototype

Paste everything below the line into a fresh session.

---

Build a clickable UI prototype of a **Security Hub ("Trung tâm bảo mật") for Techcombank
Mobile**, a Vietnamese retail banking app. This is a design mockup for product/BA work —
label it as a prototype, use fictional data only, and never collect real credentials.

## Output

One self-contained `index.html`. No build step, no framework, no npm. Vanilla HTML + CSS +
JS inline in the single file. The only external request is Google Fonts. Icons are inline
SVG you author yourself — no icon library, no emoji as UI icons.

## Language

Entire UI in Vietnamese with correct diacritics. Currency as `200.000.000₫` (dot
separators). Dates as `30/07/2026`. Status time `9:41`.

## Device frame

Render inside a phone mockup centred on a tinted page, with a small uppercase caption
above it reading `PROTOTYPE — TECHCOMBANK MOBILE · TRUNG TÂM BẢO MẬT (SECURITY HUB)`.

- Shell 458×960, radius 62px, 14px bezel, dark body, inner hairline ring, soft drop shadow
- Screen clipped at radius 48px, `overflow:hidden`
- Dynamic Island notch 126×37 pinned top centre
- Home indicator pill 148×5 pinned bottom centre — **keep all screen content clear of it**
- Each screen owns its own 58px status bar (time left, signal + battery SVG right)

## Design tokens

Define these as CSS custom properties on `:root` and derive every colour from them:

```
--red:#E01327   --red-dark:#A80F1F   --red-tint:#FDECEC
--ink:#141318   --ink-soft:#6B6970   --ink-faint:#A29FA8   --icon:#403E46
--bg:#F2F1F4    --surface:#FFFFFF    --line:#EDEBF0
--green:#1EAE5F --green-tint:#E5F5EF --amber:#A9670E --amber-tint:#FCF1DE
--r-lg:26px --r-md:18px --r-sm:12px --pill:100px
--shadow: 0 1px 2px rgba(28,27,31,.04), 0 8px 24px -12px rgba(28,27,31,.12)
```

Typeface: **Inter only**, weights 400–800, from Google Fonts. Two role tokens
(`--font-d` display, `--font-b` body) both pointing at Inter, so the display face can be
swapped later in one place. Headings 800 with `letter-spacing:-.02em`; uppercase
section labels 12px/700 with positive tracking in `--ink-faint`.

Semantic colour is separate from the brand red: green = healthy, amber = needs attention,
red = blocked or destructive.

## Navigation

A stack of absolutely-positioned screens inside the frame. `navigateTo(id)` pushes:
incoming screen slides in from `translateX(100%)`, outgoing parks at `translateX(-28%)`.
`goBack()` pops. ~380ms, `cubic-bezier(.32,.72,.35,1)`. `home` is the root screen.

## Screens

### 1. `home` — Trang chủ

Orange-red gradient hero (`#EE4B22 → #F16A33 → #F59463`) with a warm radial highlight.

- **Header row:** circular avatar `TM` with `Inspire` beneath on the left. On the right,
  one row of three 40px white circular icon buttons, left to right:
  **shield → search → bell**. The shield opens the Security Hub and carries a small
  amber dot while a security alert is unresolved. The bell carries a red `19` badge.
  Search and bell are placeholders that fire a toast.
- **Balance card:** white, inset from the left so it aligns past the avatar.
  `Số dư hiện có ⌄` / `VND 60.130.050` / eye icon.
- **Promo strip:** translucent panel, `Sinh lời tự động` + one line of body + dark pill
  button `Xem chi tiết`.
- **Quick actions:** white rounded panel overlapping the hero bottom, 5 icon+label
  columns — Gửi tiết kiệm · Thanh toán hoá đơn · Quét mã QR · Sinh lời tự động ·
  Tính năng khác.
- Then on the grey body: a dismissible `Lì xì` banner; `Dành cho bạn` with one promo card
  (`XU HƯỚNG MỚI` tag, Sinh Lời Rinh Lộc copy); `Lời nhắc` with two cards (Khám phá
  Techcombank Mobile with a progress bar at 1/2, Kích hoạt thẻ tín dụng with a card
  thumbnail and CTA); `Tiện ích` with a **Biểu đồ tài sản** donut
  (conic-gradient, 1.36B centre, legend Tài khoản 600 Tr / Tiết kiệm 260 Tr / Đầu tư 300 Tr
  / CCTG 200 Tr); `Lịch sử giao dịch` with 3 rows, the last one a green credit.
- **Bottom tab bar**, 5 tabs, first active in red: Trang chủ · Tài khoản & Thẻ ·
  Chuyển tiền & Thanh toán · Techcombank Rewards · Tổng quan tài sản. Must clear the
  home indicator.

### 2. `hub` — Trung tâm bảo mật

Back chevron, red eyebrow `TÀI KHOẢN · BẢO MẬT`, 29px title, one-line subtitle.

- **Tổng quan bảo mật** card — 3 quick stats with status dots: Thiết bị (amber,
  `1 đang hoạt động`), Sinh trắc học (green, `Đã bật`), Cảnh báo (green, `Đang bật`).
- **Amber alert banner** — "Phát hiện đăng nhập từ thiết bị khác · iPhone 13 · 2 ngày
  trước". Tapping it goes to the devices screen.
- **Danh mục bảo mật** — 2-column grid of 6 cards, each with an icon tile, title,
  one-line status and a corner status dot:
  Thiết bị & phiên đăng nhập (amber) · Xác thực & sinh trắc học · Hạn mức & kiểm soát GD ·
  Quản lý thẻ · Quyền riêng tư & dữ liệu (amber) · Cảnh báo & thông báo.
- Footnote: Techcombank never asks for your PIN or biometrics by phone or text.

### 3. `devices` — Thiết bị & phiên đăng nhập

Header has an info button opening a bottom sheet explaining the **1-device policy**.

- Intro line: only **1 thiết bị** may be linked at a time; registering a new one
  automatically unlinks the previous.
- **Thiết bị đang hoạt động:** Samsung Galaxy S23, `Đang hoạt động` pill, Đà Nẵng,
  registered 30/07/2026, with a red `Gỡ thiết bị` action.
- **Cảnh báo đăng nhập:** iPhone 13, attempted 2 days ago, in an amber box asking
  "is this you?" with two buttons — `Đúng là tôi — đổi thiết bị` and
  `Không phải tôi — báo cáo`. Either one resolves the alert everywhere.
- **Đăng nhập trên trình duyệt** — see the feature spec below.
- **Lịch sử thiết bị:** iPhone 15 Pro (removed 30/07/2026), iPad Air (removed 15/03/2026).

### 4. `auth` — Xác thực & sinh trắc học

`Đăng nhập`: Face ID (toggle, on) · Mã mở khoá (updated 20 Thg 3, 2026) · Mật khẩu
(updated 25 Thg 5, 2026) · Quản lý chữ ký số.
`Xác thực giao dịch`: biometric transaction auth — **locked on, disabled**, sub-label with
a padlock reading `Bắt buộc theo quy định NHNN` · VNeID link, status verified.
Close with a red-tint callout explaining the State Bank of Vietnam mandates biometric
auth for high-value transactions, so the bank cannot switch it off for you.

### 5. `limits` — Hạn mức & kiểm soát giao dịch

Three limit rows, each with name, amount in red, a usage bar and a used-today line:
Chuyển khoản/ngày 200.000.000₫ (6% used, green) · Rút tiền ATM/ngày 20.000.000₫ (0%) ·
Thanh toán online/ngày 50.000.000₫ (30%, amber). Callout: transactions over
**10.000.000₫** (or 20.000.000₫/day) need face verification per SBV rules. Dark pill
button `Điều chỉnh hạn mức` that fires a toast.

### 6. `cards` — Quản lý thẻ

Teal gradient hero with a back control and a Visa Signature card (`•••• 4821`, NGUYEN VAN
A, 12/29) on a dark-red gradient. Below: Khoá thẻ tạm thời · Thanh toán trực tuyến (on) ·
Thanh toán tại nước ngoài (off) · Rút tiền tại ATM (on); then Xem thông tin thẻ and
Đặt hạn mức thẻ; then a second card (`•••• 1190`, Mastercard World, graphite gradient)
with its own three toggles. Freezing a card desaturates its artwork and reveals a rotated
`ĐÃ KHOÁ` stamp.

### 7. `privacy` — Quyền riêng tư & dữ liệu

`Ứng dụng có quyền truy cập`: MoMo (xem số dư) and ZaloPay (khởi tạo lệnh thanh toán),
each with a red `Thu hồi` action that animates the row out.
`Dữ liệu cá nhân`: spending personalisation toggle (on) · Xem lịch sử truy cập dữ liệu.

### 8. `alerts` — Cảnh báo & thông báo

Push for every transaction (on) · SMS above 5.000.000₫ (on) · new-device login alert
(**locked on, disabled**, `Luôn bật để bảo vệ bạn`) · monthly security email digest (off).

## Feature: Khoá đăng nhập trên trình duyệt

A section on the **devices** screen controlling how Internet Banking on the web can be
logged into. Default **off**. The two states are not symmetrical:

| Toggle | Meaning |
|---|---|
| **Off** | Web login is allowed but every attempt must be confirmed in the app. Entering the correct password in a browser sends a push; the session opens only when the customer taps **Duyệt đăng nhập**. Show a green-tint box explaining this plus a button `Xem thử thông báo duyệt`. |
| **On** | Web login is blocked outright. Every browser attempt is refused immediately even with the correct password, and **no approval notification is sent**. Show a red-tint box with a padlock saying so and telling the customer to switch it off when they need web banking again. |

`Xem thử thông báo duyệt` opens a bottom sheet **Yêu cầu đăng nhập** listing
Trình duyệt `Chrome · Windows 11`, Vị trí `Hà Nội, Việt Nam`, IP `113.161.44.28`,
Thời gian `9:41 · Hôm nay`, with `Từ chối` and `Duyệt đăng nhập` actions that each
close the sheet and fire a toast.

## Interactions that must work

- Push/pop navigation across all 8 screens, with a back control on every non-root screen
- Generic toggle switches; switches marked locked stay on and ignore taps
- **Cross-screen state:** resolving the flagged login (either button) simultaneously hides
  the hub's amber banner, flips the devices cluster card to green with the text
  `Thiết bị đáng tin cậy`, changes the Thiết bị quick stat to `Đáng tin cậy` in green,
  and clears the amber dot on the home screen's shield icon
- Remove the active device → row replaced by a confirmation note
- Freeze/unfreeze each card independently
- Revoke a third-party app → row collapses and is removed
- Two bottom sheets (1-device policy, login approval) with backdrop-tap to dismiss
- A single toast component, bottom centre, auto-hiding after ~2.2s

## Build quality

Layout with flex/grid and `gap`. Hide scrollbars inside the frame. Close every element,
quote every attribute, keep keyboard focus visible, respect `prefers-reduced-motion`.
Watch for content colliding with the home indicator. The design commits to one light
visual world — no dark mode — but every colour must be set explicitly so the page holds
on any host background.
