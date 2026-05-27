# Privacy Policy — Gomi (ゴミわける)

**Last updated: 2026-05-28**

Gomi is a Japanese garbage-sorting calendar built by a small team in Tokyo. We
take privacy seriously — the app collects the minimum it needs to work and
keeps almost everything on your device. This policy explains what we do and
do not do with your information.

If you have any questions, contact us at **<jaydeepsinghkaushik@gmail.com>**.

---

## 1. What we collect

### 1.1 On your device, never transmitted

The following live in local storage (`AsyncStorage`) on your phone only.
We never upload them and they leave your device only if you reinstall and
restore from an iCloud/Google backup.

- Your selected ward (e.g. `tokyo_shibuya`), town (町名), and chōme (丁目).
- Your preferred language (Japanese or English) and colour mode (bold or
  pastel).
- Your reminder settings (on/off and the hour).
- Your sweep-checklist customisations (the items you add or remove under
  "Around the house").
- A small cursor that controls which sponsored card you see in the home
  screen rotation.
- Whether you have an active Gomi Premium subscription, and if so, which
  plan (yearly or lifetime). The receipt itself stays with Apple or Google.

### 1.2 Sent over the network

We contact a handful of services to make the app work. Each interaction
sends only what is described below.

- **Firebase Firestore (Google LLC, USA).** When you select a ward, the
  app downloads that ward's collection schedule JSON. Firestore receives
  the ward identifier (e.g. `tokyo_shibuya`) and an anonymous request — no
  user ID, no email, no postal code.
- **Google Gemini API (Google LLC, USA).** If you use the Scan feature to
  identify an item, the photo you take is sent to Google's Gemini service
  and returned as a classification. Photos are not stored by Gomi and are
  not used to train any model. Gemini's own data-handling terms apply to
  the transient request; see Google's policy for details.
- **Google AdMob (Google LLC, USA).** _(When enabled — currently not
  shipping in this build.)_ Shows a single native ad on the home screen.
  AdMob may collect a non-permanent advertising identifier (IDFA on iOS,
  AAID on Android) **only if you grant the App Tracking Transparency
  prompt**. If you decline, AdMob serves only non-personalised ads. You
  can also disable ads entirely by upgrading to Gomi Premium.
- **Apple App Store / Google Play.** Premium purchases are processed by
  Apple or Google. We never see your payment information. We do receive a
  signed receipt confirming an active entitlement; we do not store your
  Apple ID or Google account.

### 1.3 Postal codes

When you enter a 7-digit postal code during onboarding, the lookup happens
entirely on the device against a bundled table. The postal code does not
leave your phone.

---

## 2. What we do NOT collect

- We do not collect your name, email address, phone number, or location.
- We do not have user accounts. There is nothing to log into.
- We do not use first-party analytics. No Mixpanel, Amplitude, Segment, or
  custom event pipeline.
- We do not sell or rent any data to anyone, ever.
- We do not run our own ad network. Ads come from AdMob only, with the
  controls described above.

---

## 3. Notifications

If you turn on reminders, the app schedules local notifications via your
operating system. Nothing is sent to a server. Turning reminders off
cancels all scheduled notifications immediately.

---

## 4. Camera

If you grant camera permission and use the Scan feature, photos are sent
to Google's Gemini API for classification (see §1.2). Photos are not
stored anywhere by Gomi — once Gemini returns the result, the photo is
discarded from device memory.

---

## 5. Children

Gomi is not directed at children under 13. We do not knowingly collect
information from anyone under 13. If you believe a child has somehow
provided us information, please contact us and we will purge it.

---

## 6. Your rights and choices

- **Delete everything Gomi knows about you:** delete the Gomi app. All
  AsyncStorage data goes with it. If you also want Apple or Google to
  forget your purchase, request a refund through them.
- **Disable ads:** purchase Gomi Premium (lifetime or yearly). The ad
  slot stops rendering and AdMob is never contacted.
- **Disable AdMob personalisation:** decline the App Tracking Transparency
  prompt. The slot continues to show non-personalised ads.
- **Disable Scan:** revoke camera permission in your phone settings.
- **Disable reminders:** toggle reminders off in the home screen sheet.
- **Access your data:** everything is on your device. There is no remote
  copy for us to send you.

---

## 7. Data retention

- Local data lives until you delete the app or clear its storage.
- Firestore requests are not logged with a user identifier and are not
  retained beyond Google's standard logging retention (about 30 days for
  request metadata).
- Gemini requests follow Google's API data-handling terms — Gomi does not
  retain a copy.
- Apple/Google retain purchase receipts under their own terms.

---

## 8. Security

The Firebase project Gomi uses is configured with Cloud Firestore
security rules that allow only read access to the public ward data
collection. There is no user-writable data in our backend. Network
requests to Firebase, Gemini, and AdMob use TLS.

---

## 9. International transfers

Google's services described above are operated from the United States.
By using Gomi you understand that the transient requests in §1.2 cross
international borders to Google's servers.

---

## 10. Changes to this policy

When this policy changes meaningfully, we will update the date at the top
of this document and surface a notice in the app at next launch. Trivial
edits (typos, link fixes) will not get a notice.

---

## 11. 個人情報保護法 (APPI)

For users in Japan: Gomi handles personal information in accordance with
the Act on the Protection of Personal Information (個人情報の保護に関する法律).
The "personal information handler" (個人情報取扱事業者) responsible for the
data described in §1.2 is the Gomi project; contact details are at the
top of this document.

---

## 12. Contact

Privacy questions, removal requests, or anything else:
**<jaydeepsinghkaushik@gmail.com>**

— The Gomi team
