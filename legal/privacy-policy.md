# ShiftBell — Privacy Policy

_Last updated: December 17, 2026_

ShiftBell ("the App", "we") is made by BORABADA. ShiftBell works without accounts and keeps your data on your device, with two optional exceptions you control: an iCloud backup to your own iCloud, and roster photos you choose to have read (below). This policy explains what the App does and does not collect.

## Data stored on your device
Your shift schedule, alarms, wake confirmations, streaks, and journal entries are stored on your iPhone. Wake photos (if you use the Selfie method) are stored locally, encrypted at rest, and deliberately excluded from iCloud/iTunes backups. We cannot see, collect, or access any of this information. The optional exceptions are the iCloud backup and roster photos, described below.

## iCloud backup (optional)
Settings ▸ iCloud backup can save a copy of your schedule, wake history and journal to **your own iCloud account**, in the private database Apple provides to this app. It lives in your iCloud storage, under your Apple Account. We have no access to it: we cannot read it, download it or delete it. You can delete it yourself from the same screen at any time.

The backup is manual — nothing is uploaded unless you tap "Back up now" — and **wake photos are excluded from it**, so they never leave the device.

## Location and weather
If you enable the morning briefing, the App uses your approximate location to fetch local weather for your shift hours through Apple WeatherKit. Location is used only to retrieve that weather; we do not store your location or share it with anyone. You can deny or revoke location access in iOS Settings — the briefing simply omits weather.

Weather data is provided by Apple Weather. The meteorological sources behind it are listed on Apple's attribution page: [Apple Weather data sources](https://weatherkit.apple.com/legal-attribution.html).

## Purchases and subscriptions
ShiftBell Pro is optional. Payments are processed by Apple. We use RevenueCat to validate and manage your subscription entitlement. RevenueCat receives a randomly generated app-user identifier and your App Store purchase/receipt information; it does not receive your name or contact details. It also receives three facts about how far setup got, attached to that same random identifier: whether a shift has been entered, whether alarms are allowed, and whether an alarm has rung. From an App Store install it also receives step markers, attached to the same identifier: that the App was opened for the first time, which first-run screens were reached (the welcome, the tour and whether it was finished or skipped), which ways of entering a first schedule were opened or saved (a pattern, a single shift, the calendar, a photo, and whether a photo could not be read), that a first working day was entered, that the free-trial card was shown on Today (and which one), that the Pro screen was opened (and from where in the App, including when it opened by itself after the first schedule or on the first open of a day), that its other plans were shown, that its purchase button was tapped (and for which plan), and how the purchase ended (started, cancelled on Apple's purchase sheet, or not completed). They contain no schedule, no times, no device identifiers and no personal data; we use them only to see where new users stop, never to contact, advertise to or profile anyone. See Apple's and RevenueCat's privacy policies for how they handle this data.

## Camera (optional)
If you choose the Selfie wake method, the App opens the camera so you can take a wake photo as proof you were up. Photos stay on your device, are encrypted at rest, and are removed automatically after 30 days. You can look at them and delete them at any time in Settings ▸ Wake confirmation ▸ Stored wake photos, or turn saving off entirely with the "Keep wake photos" switch. Nothing is uploaded, and they are excluded from backups. The Place method compares the photo against the reference you registered and discards it without storing it. Photographing a work roster is different: see "Roster photos" below.

## Roster photos (optional)
If you choose a photo of your work roster to be read, the App sends that photo (including any names printed on it) and any note you add to it, through our server, to OpenAI, L.L.C. in the United States, which reads it and returns the shifts. This happens only after you agree on the notice that appears before the first photo is sent.

- **Our server** (run by Cloudflare, Inc. in the United States) passes the photo on and does not store it or log its contents. For each request it records only the time, the result and the region the request came from, and Cloudflare keeps that record for up to 7 days.
- **Monthly allowance:** photo reading is part of ShiftBell Pro and covers up to 20 photos a month. To check this, the App also sends the record of your purchase that Apple signed. The server confirms Apple's signature and keeps only a code made from the purchase's transaction number with a secret key, together with how many photos were read that month, for up to 45 days. The code cannot be turned back into the transaction number or your Apple Account.
- **OpenAI** may keep the photo and its reading for up to 30 days to detect abuse, and does not use them to train its models. OpenAI processes them as our service provider under its Data Processing Addendum; transfers from the EU and UK rely on the European Commission's Standard Contractual Clauses.
- **Withdrawing:** Settings ▸ Roster photos ▸ Withdraw consent. Nothing more is sent, and you will be asked again before any later photo. You can always enter shifts by hand instead; declining does not limit the rest of the App or ShiftBell Pro.
- Photo reading is not offered in mainland China, Hong Kong or Macau.

### Overseas transfer (for users in Korea · 개인정보 국외 이전)
- Recipients: OpenAI, L.L.C. (privacy@openai.com), United States, which reads the photo; and Cloudflare, Inc., United States, which runs our server and passes the photo on
- Items: the roster photo you choose (which may include names) and any note you add; for Pro, Apple's signed record of your purchase (to Cloudflare only)
- When and how: when you tap to read a roster, over an encrypted connection through our server
- Purpose: reading the shifts on the roster, and counting the monthly photo allowance
- Retention: up to 30 days at OpenAI, then deleted. Cloudflare does not store the photo; the request record above is kept for up to 7 days, and the monthly count for up to 45 days
- Refusing: do not agree on the notice, or withdraw in Settings; you can still enter shifts by hand

한국어 안내 (개인정보 보호법 제28조의8):
- 이전받는 자: OpenAI, L.L.C.(미국, privacy@openai.com): 근무표 읽기 / Cloudflare, Inc.(미국): 당사 서버 운영 및 사진 전달
- 이전 항목: 사용자가 고른 근무표 사진(이름이 포함될 수 있음)과 덧붙인 메모, Pro 이용 시 Apple이 서명한 구매 기록(Cloudflare에만)
- 이전 시기·방법: 사용자가 근무표 읽기를 누를 때, 당사 서버를 거쳐 암호화된 통신으로 전송
- 이용 목적: 근무표의 근무 읽기, 월 사진 한도 확인
- 보유·이용 기간: OpenAI 최대 30일 후 삭제. Cloudflare는 사진을 저장하지 않으며, 요청 기록(시각·결과·지역)은 최대 7일, 월 사용 횟수는 최대 45일간 보관
- 거부 방법과 효과: 안내에 동의하지 않거나 설정 ▸ 근무표 사진 ▸ 동의 철회. 이 경우에도 근무를 직접 입력해 앱을 그대로 사용할 수 있습니다

## Calendar (optional)
If you turn on holidays or calendar features, the App reads your device calendars to show holidays and events alongside your shifts. This is read-only, stays on your device, and can be turned off in Settings or revoked in iOS Settings.

## Microphone and voice commands (optional)
If you tap the microphone, the App listens until you stop talking and turns what you say into text on your iPhone, using Apple's on-device speech recognition. No audio is recorded, and neither the audio nor the text is sent to us or to anyone else. You can deny or revoke microphone and speech recognition access in iOS Settings; the rest of the App keeps working. If you ask Siri to run one of the App's shortcuts, Siri is Apple's service and Apple's privacy policy applies to it.

## Notifications
The App schedules local alarms and reminders on your device. These are generated and delivered locally; no push server is involved.

## Apple Intelligence (optional)
On supported devices, the weekly reflection in Insights uses Apple Intelligence on-device to turn your own journal entries into a couple of sentences. It runs on your iPhone and nothing is sent to us. Voice commands use it the same way, on the iPhone, to understand what you said. On devices without Apple Intelligence the feature is hidden and the rest of the App is unaffected.

## What we do NOT do
We do not use accounts or logins. We do not show ads. We do not use third-party analytics or tracking SDKs. We do not sell or rent your personal data, and we share it only as described in "Roster photos".

## Data retention and deletion
Because your data lives on your device, you are in control: you can reset your calendar in Settings, and deleting the App removes everything it stored on the iPhone, including journal entries, wake records and any wake photos. Roster photos are not kept by us; OpenAI deletes them within 30 days.

If you made an iCloud backup, that copy stays in **your own iCloud** after the App is deleted — that is what makes it a backup. Remove it with Settings ▸ iCloud backup ▸ Delete iCloud backup, or from your iCloud storage settings. Subscription records are held by Apple and RevenueCat under their own policies.

## Children
ShiftBell is intended for a general audience of working adults and is not directed to children under 13.

## Changes to this policy
We may update this policy as the App changes. Material changes will be reflected here with a new date.

## Contact
Questions? Contact BORABADA (보라바다) at borabada77@gmail.com.
