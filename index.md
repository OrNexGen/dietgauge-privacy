# DietGauge: Sodium & Sat Fat — Privacy Policy

**Last updated:** 2026-12-31  
**Official live policy:** [https://ornexgen.github.io/dietgauge-privacy/](https://ornexgen.github.io/dietgauge-privacy/)  
**Contact:** organizer.next.generation@gmail.com  
**Application ID:** `com.ornexgen.dietgauge`  

This privacy policy explains how the Android application **DietGauge: Sodium & Sat Fat** ("DietGauge", "the app", "we", or "us") handles user data and protects your privacy.

## Summary

- **On-Device Personal Data Storage:** The app operates without user accounts. All food logs, companion vitals, fluid intake logs, medication checklist records, custom recipes, daily journal notes, and nutritional targets are stored exclusively on your device in private local databases.
- **Optional Anonymous Missing-Food Reports (Opt-In):** Disabled by default. Only when you explicitly opt in when adding a new missing food (after a search or unrecognized barcode) does DietGauge send an anonymous report (food name, optional barcode, normalized search query, entered portion/nutrients for matching only, app locale, and app version—no account, device ID, or meal timestamp) to **Supabase** to help prioritize catalog additions. Reports are retained for up to **180 days**, and turning off the toggle in **Settings > Data & Sync > Catalog contributions** immediately deletes unsent local reports.
- **100% Ad-Free & Tracker-Free:** The app contains zero advertisements, no developer-operated analytics SDKs, and zero advertising identifiers (no Google Advertising ID / AAID). Bundled ONNX Runtime models run strictly offline with zero telemetry; Google ML Kit (used on-device for barcode scanning and fallback OCR/image labeling) may transmit standard diagnostic and API performance metrics to Google in accordance with Google Play Services disclosures.
- **On-Device Offline Catalog & Public Nutrient Queries:** Instant offline food searches, dining-out estimates (`3,100+` read-only estimates), starter recipe templates (`2,250+` read-only templates), and quick nutrient lookups use a bundled, read-only local food catalog (`15,100+` foods across USDA Foundation, SR Legacy, FNDDS, Health Canada CNF, UK CoFID, French ANSES Ciqual 2025, and curated EU regional staples across 7 languages) stored strictly on your device with zero network requests. Live online food searches and barcode lookups query public and open food databases (USDA FoodData Central and Open Food Facts) without transmitting user accounts, names, or personal identifiers. Optional Open Food Facts front product photos (disabled by default, Wi-Fi-only by default, cached locally up to 30 MB and clearable in **Settings > Nutrition**) are fetched only when explicitly enabled.
- **Privacy-Preserving Camera & On-Device ML Vision:** Camera access and optional photo gallery selection are used strictly on-device for barcode scanning, on-device food recognition image classification, and photographing packaged food nutrition facts or ingredients labels (OCR text recognition). All image analysis, candidate labeling, and text extraction occur 100% locally on your device via bundled ONNX Runtime models (TinyCLIP / PaddleOCR) and/or Google ML Kit; no photos, images, or visual embeddings are ever uploaded, stored on developer servers, or transmitted across the internet.
- **Privacy-Preserving Voice Input & Dictation:** Optional voice input for food search, name fields, daily notes, blood pressure notes, fluid beverage notes, and doctor questions uses your device's platform speech recognition when online, or an optional downloadable **Offline Voice Pack** (on-device multilingual Whisper, `RECORD_AUDIO` requested lazily only on the first on-device voice pack mic tap—offline, while online with **Always use on-device (Private)** enabled, or on recognizer fallback) with explicit in-app user consent. For the on-device voice pack, audio is captured strictly in RAM (15s cap for food search and name fields / 30s cap for daily notes, blood pressure notes, fluid beverage notes, and doctor questions), never written to disk, and never uploaded or streamed to any server; only the resulting transcribed text string is returned directly to the active input field.
- **Health Connect Limited Use Compliance:** Optional Android Health Connect synchronization operates strictly on-device between your local health apps. Health data is never sold, never transferred to third parties or developer servers, never used for advertising, and never used to train artificial intelligence (AI) or machine learning (ML) models.
- **Local-Only Reminders:** Scheduled meal, morning vitals, and caregiver export reminders are generated 100% on-device by the Android operating system. No cloud push servers, push tokens, or remote messaging services are used.
- **Offline Data Portability & Encryption:** You can export and restore complete offline backups (`.json`, compressed `.json.gz`, or optional AES-256-GCM password-encrypted `.dgenc.json`) and clinical reports (with optional AES-256 PDF / CSV-ZIP password protection) at any time by saving directly to device storage or sharing via your device's system share sheet.

---

## Information Stored on Your Device

DietGauge stores your health and dietary information strictly on your local device within the application's private SQLite databases and app preferences storage:

- **Food Intake Logs:** Food item titles, portion sizes (grams or household units), meal categories (Breakfast, Lunch, Dinner, Snack), logging timestamps, full nutrient breakdowns (sodium, saturated fat, calories, and any enabled companion metrics), and optional product barcodes.
- **Companion Vitals:** Blood pressure records (systolic, diastolic, pulse rate, measurement arm) and morning dry weight logs.
- **Fluid Intake Records:** Fluid intake entries, drink types, volume amounts (ml or fl oz), and logging timestamps.
- **Medication Checklist Records:** Morning and evening medication-taken timestamps and adherence status (stored strictly on-device for patient routine tracking).
- **Templates, Product Verdicts & Notes:** User-created combo meal templates, custom food recipes, packaged product quality verdicts, appointment-prep questions, and daily dietary context notes.
- **Nutritional Targets & Preferences:** Selected cardiovascular target thresholds, display units, app language, and theme choices.
- **Disclaimer Acknowledgement:** The accepted disclaimer version and timestamp.
- **Bundled Offline Food Catalog:** A read-only local SQLite reference database (`food_catalog.db`) extracted from the app's bundled public USDA Foundation, SR Legacy, and FNDDS, Health Canada CNF, UK CoFID, French ANSES Ciqual 2025, and curated EU regional datasets (`15,100+` foods, multilingual aliases, `3,100+` dining-out estimates, and `2,250+` starter recipe templates across 7 languages) so common food, dining-out, recipe template, and quick nutrient lookups work 100% offline.
- **Optional Product Photo Cache:** If you opt in to showing product photos in **Settings > Nutrition**, downloaded Open Food Facts front product thumbnails are cached strictly on-device in the app's private cache directory (up to 30 MB LRU cache) and can be deleted anytime via **Clear photo cache**.
- **Optional Missing-Food Report Outbox (Local Queue):** If you opt in to sharing missing foods anonymously, pending reports are queued locally in SQLite until transmitted over HTTPS and then marked sent for per-device deduplication. Turning off **Report missing foods anonymously** in **Settings > Data & Sync > Catalog contributions** immediately deletes any unsent local reports.
- **Optional Offline Voice Recognition Pack (`voice_pack`):** If you download the optional on-demand offline voice pack (~190 MB via Google Play Asset Delivery), the quantized multilingual Whisper model is stored strictly on your device for offline speech recognition. Microphone audio is processed strictly in RAM and is never saved to disk or backups. Only your **Always use on-device (Private)** preference is included in backups; pack install state and download consent remain device-local, and you can delete the pack anytime in **Settings > General > Offline Voice Pack**.

Except for optional, explicitly opted-in anonymous missing-food reports described below, we have no access to this data, operate no cloud databases to receive it, and never sell or transfer it. This data is permanently removed if you clear the app's data in Android system settings or uninstall the application. Android Auto-Backup is explicitly disabled, ensuring your health and dietary data remains strictly on your device unless you manually export a backup.

---

## Device Permissions Disclosures

The application declares and requests only permissions strictly necessary to provide its core features. DietGauge does not request background location, contacts, phone state, or external storage permissions.

### 1. Camera, Food Recognition & Label OCR (`android.permission.CAMERA`)
- **Purpose:** Used for scanning packaged food barcodes to look up nutritional values, capturing or selecting photos to recognize food items via on-device machine learning classification, and capturing photos of physical nutrition facts or ingredients labels on food packaging for automated on-device text recognition.
- **Barcode Network Lookup:** Barcode image recognition occurs entirely on-device to decode the product digits. The resulting numeric code is then queried against public online databases (USDA FoodData Central / Open Food Facts) as disclosed under *Network Access* below; camera images or video feeds are never transmitted.
- **On-Device Food Recognition:** When taking a photo of a meal or selecting a photo from your gallery in 'Food' scanner mode, image classification is performed entirely on your device using bundled local ONNX Runtime models (TinyCLIP) with Google ML Kit as an on-device fallback. The camera strictly classifies food candidate item names (e.g., 'Banana', 'Broccoli') without estimating calories or nutrients from raw pixels. The identified item label is then queried against public food databases only if you choose to search and log it. Captured photos are processed in temporary memory and immediately discarded—no photos are ever uploaded or transmitted.
- **On-Device Optical Character Recognition (OCR):** When snapping a nutrition facts or ingredients label photo (or choosing an existing image from your photo library), text recognition is performed entirely on your device using local ONNX Runtime (PaddleOCR) and/or Google ML Kit machine vision (where used, the ML Kit OCR model may be downloaded automatically by Google Play services). Unlike barcode lookups, label text recognition, ingredient quality checks, and nutrient parsing occur entirely on-device with zero network requests.
- **Zero Remote Transmission & Ephemeral Processing:** Captured food photos and label images are processed strictly on-device in temporary local cache to extract item candidate labels, ingredients text, or nutrient numbers, and are immediately discarded. No photos, image frames, or visual embeddings are ever sent to developer servers or third parties.
- **Photo Selection (Zero Extra Permissions):** When selecting an image from your photo library, the app utilizes the native Android Photo Picker, granting temporary access only to the single photo you choose without requesting broad storage or media permissions.
- **Optional:** Camera and photo access are strictly optional and requested only when using the barcode scanner, food recognition, or nutrition label OCR feature. If declined, all other app features—including manual food logging, the bundled offline food catalog, and USDA text search—remain fully functional.

### 2. Network Access (`android.permission.INTERNET`, `android.permission.ACCESS_NETWORK_STATE`)
- **Purpose:** Used to make outbound HTTPS queries to public food databases when you perform live online food searches, scan barcodes, or opt in to loading Open Food Facts product front photos, and—solely when you explicitly opt in—to submit anonymous missing-food reports (bundled offline catalog searches, bundled food illustrations, and quick nutrient lookups operate completely on-device without network access).
- **Network Type Check (`ACCESS_NETWORK_STATE`):** Used strictly on-device via Android's `ConnectivityManager` to verify whether your device is connected to Wi-Fi before downloading optional product photos when **Wi-Fi only** is enabled, and to check internet connectivity (`NET_CAPABILITY_INTERNET` + `NET_CAPABILITY_VALIDATED`) so DietGauge can show an offline notice before launching Android voice recognition (`FEAT-106`). DietGauge never reads Wi-Fi network names (SSIDs), BSSIDs, IP addresses, or network telemetry.
- **Scope:** Connects only to the **U.S. Department of Agriculture (USDA) FoodData Central** REST API, the **Open Food Facts** public database API (and, solely when product photos are enabled, Open Food Facts image hosts `images.openfoodfacts.org` / `static.openfoodfacts.org`), and—solely when you opt in to anonymous missing-food reporting—our **Supabase** (`*.supabase.co`) ingestion endpoint.
- **Zero Tracking:** No user profile, device identifier, advertising identifier, or personal health log is ever transmitted. The app does not use crash-reporting endpoints or developer-operated analytics services (Google ML Kit on Android may communicate standard diagnostic and API performance metrics directly with Google Play Services).

### 3. Local Reminders (Meal, Morning Vitals & Caregiver Export) (`android.permission.POST_NOTIFICATIONS`, `android.permission.RECEIVE_BOOT_COMPLETED`, `android.permission.VIBRATE`)
- **Purpose:** Used to deliver optional, scheduled local reminders at times configured by the user—including meal logging reminders, morning vitals check-in reminders (blood pressure and morning dry weight), and weekly caregiver report export reminders.
- **`POST_NOTIFICATIONS`:** Requested on Android 13 (API level 33) and higher to display scheduled local notifications for user-configured meal, morning vitals, and caregiver export reminders.
- **`RECEIVE_BOOT_COMPLETED`:** Allows the app to restore locally scheduled reminder alarms after your device is restarted, ensuring your chosen reminders continue without requiring you to manually open the app.
- **`VIBRATE`:** Allows your device to vibrate when a reminder notification fires, according to your system sound and vibration settings.
- **100% Local Scheduling:** All reminders are scheduled entirely on-device using Android's local alarm scheduler (`AlarmManager` / `NotificationManager`). DietGauge does not use Firebase Cloud Messaging (FCM), push notification servers, device push tokens, or remote tracking. If you disable reminders, all scheduled alarms are immediately canceled.

### 4. Microphone (Optional On-Device Offline Voice Pack) (`android.permission.RECORD_AUDIO`)
- **Purpose:** Used solely when you use the optional downloadable **Offline Voice Pack** (on-device multilingual Whisper speech recognition) for food search, name fields, daily notes, blood pressure notes, fluid beverage notes, or doctor questions—whether offline, while online with **Always use on-device (Private)** enabled, or as a fallback when platform speech recognition is unavailable. Standard online voice input delegates to Android's system speech recognizer and does not use `RECORD_AUDIO` directly.
- **Lazy Runtime Request & Recovery:** Microphone access is requested only on your first microphone tap that uses the on-device voice pack (offline, under **Always use on-device (Private)**, or on recognizer fallback)—never at app launch or during standard online system-intent use. If denied permanently, DietGauge keeps working normally and offers a shortcut to Android App Settings if you choose to enable it later.
- **RAM-Only, 100% On-Device Processing:** Captured audio (16 kHz mono PCM, hard-capped at 15 seconds for food search and name fields and 30 seconds for daily notes, blood pressure notes, fluid beverage notes, and doctor questions, with automatic silence stop) stays exclusively in temporary device RAM during transcription and is immediately discarded. No audio recordings are ever written to disk, stored in backups, or uploaded to any server.
- **Optional & Removable:** The offline voice pack (~190 MB) is delivered on demand via Google Play Asset Delivery only after you accept the in-app privacy disclosure (Wi-Fi by default; explicit confirmation dialog for cellular). You can delete the pack and reclaim storage anytime in **Settings > General > Offline Voice Pack** (even after downgrading to Free).

---

## Android Health Connect Integration & Data Disclosures

DietGauge provides optional, user-controlled integration with **Android Health Connect** (`androidx.health.connect.client`), allowing you to synchronize dietary intake and vital signs with your device's unified health ecosystem.

### Health Connect Permissions Requested & Purposes
When you enable Health Connect sync, DietGauge may request access to the following permissions:
- **`android.permission.health.WRITE_NUTRITION`:** Writes nutrition data logged in DietGauge (food name, meal type, calories, total carbohydrates, protein, total fat, sodium, saturated fat, trans fat, dietary fiber, total sugars, cholesterol, and potassium) to Health Connect, allowing other compatible health apps to reflect your dietary intake.
- **`android.permission.health.READ_BLOOD_PRESSURE`:** Reads resting systolic and diastolic blood pressure measurements from Health Connect (e.g., from connected blood pressure monitors or compatible health apps).
- **`android.permission.health.READ_WEIGHT`:** Reads body weight measurements from Health Connect (e.g., from smart scales or companion fitness apps).

### Compliance with Google Play Health Connect Policy & Limited Use Requirements
DietGauge strictly complies with the **Google Play Health Connect Policy**, including the **Limited Use Requirements**:
1. **Never Sold to Third Parties:** We do not sell, rent, lease, or monetize Health Connect data under any circumstances.
2. **Never Transferred to Third Parties or Developer Servers:** Health Connect data is accessed and processed strictly on your local device. It is never transferred to external servers, cloud databases, or third parties.
3. **Never Used for Advertising:** Health Connect data is never used or disclosed for personalized, retargeted, interest-based, or generalized advertising or marketing.
4. **Never Used for Artificial Intelligence / Machine Learning Training:** Health Connect data is never used to train machine learning models, artificial intelligence algorithms, or large language models.
5. **Used Solely for User-Facing Health Awareness:** All data accessed through Health Connect is used exclusively to provide and improve user-facing cardiovascular and dietary tracking features directly requested by the user.

### User Control, Transparency, and Revocation
- **Explicit User Control:** Health Connect integration is entirely optional and disabled by default. No health data is read from or written to Health Connect until you explicitly initiate synchronization.
- **Permission Management:** You can grant, deny, or revoke individual Health Connect permissions at any time directly in Android system settings (**Settings > Security & privacy > Privacy > Health Connect > App permissions > DietGauge**).
- **Data Deletion:** You can view, manage, and delete any data synchronized by DietGauge directly within the Android Health Connect management interface or by clearing DietGauge's local app storage.

---

## Food Search and Barcode Lookup (USDA FoodData Central & Open Food Facts)

When you look up nutritional data:
- **Bundled Offline Food Catalog & Quick Lookup (100% On-Device):** Instant food searches, dining-out estimates, starter recipe templates, and quick inline nutrient lookups first query a bundled, read-only local SQLite catalog (`15,100+` foods across USDA Foundation, SR Legacy, FNDDS, Health Canada CNF, UK CoFID, French ANSES Ciqual 2025, and curated EU regional staples, plus `3,100+` dining-out estimates and `2,250+` starter recipe templates across 7 supported languages) directly on your device with zero network requests. Curated EU regional staples are compiled from the Bulgarian Food Composition Tables (Bulgarian FCT), the Spanish BEDCA food composition database, and EFSA data for offline use in this app and are not an official publication of, or endorsed by, these bodies.
- **Online Text Search:** When you run a live online food search (or request expanded USDA results beyond the offline catalog), your search query is sent via HTTPS to the **U.S. Department of Agriculture (USDA) FoodData Central** REST API to retrieve public-domain nutritional information.
- **Barcode Lookup:** When you scan a packaged food barcode, the app queries **USDA FoodData Central** and **Open Food Facts** (an open crowdsourced database made available under the Open Database License, ODbL v1.0) to retrieve product names and reported nutrient profiles.
- **Optional Product Photos (Opt-In):** Disabled by default and restricted to Wi-Fi by default. When enabled in **Settings > Nutrition > Food Display & Photos**, DietGauge fetches front product thumbnails from `images.openfoodfacts.org` or `static.openfoodfacts.org` over HTTPS (Creative Commons Attribution-ShareAlike 3.0, CC-BY-SA 3.0) and stores them in a local 30 MB LRU cache that you can clear anytime. Turning off **Show food images & photos** stops new image fetches and hides all food images.
- **Zero Personal Identifiers:** No user accounts, personal names, device identifiers, or tracking tokens are sent with search or barcode requests. As with any standard internet request, the third-party service receives the query and can see your device's IP address. For more details on their data handling, refer to the [USDA FoodData Central Privacy Policy](https://www.usda.gov/privacy-policy) and [Open Food Facts Privacy Policy](https://world.openfoodfacts.org/privacy).

---

## Optional Anonymous Missing-Food Reports (Supabase)

To help prioritize missing items in our offline food catalog, DietGauge offers an optional, **anonymous missing-food report** feature (available only in builds configured with reporting keys):

- **Strictly Opt-In & Disabled by Default:** Reporting is turned off by default and is triggered only when you explicitly opt in while saving a **new** manually added food after an online/offline search or after a barcode lookup finds no match. Edits to existing entries, custom recipes, meal combos, and ingredient edits are never reported.
- **Data Sent (Deduplicated Once Per Device):** A normalized and raw food name, optional EAN/UPC barcode, normalized search query text, your entered portion size and nutrient values (used strictly for sanity-checking and matching—catalog additions are always sourced from canonical public databases, never user-typed entries), app locale, and app version. Each unique food/barcode key is queued and sent at most once per device.
- **Data Never Sent:** No user account, name, email address, device identifier, advertising ID (AAID), meal timestamp, food intake log, or companion vitals record is ever included.
- **Processor (Supabase):** Reports are sent over HTTPS to a **Supabase** managed PostgreSQL database configured with insert-only anonymous Row-Level Security (RLS) so clients cannot read other users' submissions. As with any HTTPS request, your IP address is transiently seen in network transit to deliver the request, but it is not stored in the reports table. See the [Supabase Privacy Policy](https://supabase.com/privacy) for details on how Supabase processes infrastructure traffic.
- **Retention & Opt-Out:** Server-side reports are retained for a maximum of **180 days** and are deleted sooner once reviewed, added to the catalog, or discarded. You can enable or disable this feature anytime in **Settings > Data & Sync > Catalog contributions > Report missing foods anonymously**; turning it off immediately deletes any unsent reports from your device's local outbox.

---

## Voice Input & Speech Dictation

When you choose to use optional voice input for food search, name fields, daily notes, blood pressure notes, fluid beverage notes, or doctor questions:
- **System Intent Delegation:** DietGauge invokes Android's native system speech recognition intent (`RecognizerIntent.ACTION_RECOGNIZE_SPEECH`), passing only your selected app language locale tag for recognition accuracy. Voice input uses your device's speech recognition service, which may send audio to its provider (for example Google) under that provider's privacy policy. DietGauge itself does not record or store audio.
- **Explicit In-App Consent & Disclosure:** Enabling voice input requires explicit user consent via an in-app privacy disclosure dialog before any speech recognition feature is activated.
- **Zero Remote Audio Transmission or Storage:** DietGauge never streams, intercepts, or stores raw audio data or recordings on remote servers or disk. We operate zero voice-processing servers: in online system-intent mode, DietGauge receives solely the final transcribed text string returned by the platform recognizer; with the optional on-device **Offline Voice Pack**, audio is captured strictly in volatile RAM and discarded immediately after transcription.
- **Offline Internet Check (`ACCESS_NETWORK_STATE`):** Used strictly on-device via Android's `ConnectivityManager` (`NET_CAPABILITY_INTERNET` + `NET_CAPABILITY_VALIDATED`) to display a localized offline notice before launching Android online voice recognition (`FEAT-106`), or to route directly to the optional on-device offline voice pack when installed.
- **Optional On-Device Offline Voice Pack (`voice_pack` / `RECORD_AUDIO`):** When eligible Pro users explicitly opt in after viewing the in-app disclosure, DietGauge downloads a quantized multilingual Whisper model (~190 MB) via Google Play Asset Delivery (Wi-Fi by default, with an explicit system confirmation dialog for cellular downloads). When using on-device voice dictation (offline, when **Always use on-device (Private)** is enabled while online, or as a fallback when platform speech recognition is unavailable), `RECORD_AUDIO` is requested lazily on the first on-device voice pack microphone tap, audio (16 kHz mono PCM, capped at 15s for food search and name fields / 30s for daily notes, blood pressure notes, fluid beverage notes, and doctor questions) is processed strictly in volatile RAM on your device, and raw audio is never saved to disk or transmitted to any server. Users can enable **Always use on-device (Private)** (optional), revoke microphone permission in Android system settings, or remove the downloaded pack anytime in **Settings > General > Offline Voice Pack**.
- **Strictly Opt-In:** Voice input shortcuts are disabled by default and can be enabled or disabled at any time in **Settings > Appearance & Display > Voice input & dictation**.

---

## Backup & Data Portability (100% Offline)

DietGauge allows you to export your complete health and nutrition history—including food intake logs, companion vitals, fluid intake, medication checklist adherence, custom recipes, packaged product verdicts, daily notes, appointment-prep questions, and customizable settings—into a portable JSON (`.json`), compressed GZip (`.json.gz`), or optional AES-256-GCM password-encrypted (`.dgenc.json`) backup file and restore it on another device or after reinstalling. When password encryption is chosen, key derivation (`PBKDF2-HMAC-SHA256`) and encryption run strictly on your device; DietGauge never stores, transmits, or can recover your backup password. Backup files are saved directly to device storage or shared solely through user-directed actions via your device's system share sheet (such as saving to local storage, Google Drive, or sending via message/email). Backup files are never transmitted to us. Apart from optional missing-food reports, we run no accounts or cloud database.

---

## Doctor & Caregiver Clinical Report Sharing (100% User-Initiated)

DietGauge includes an optional clinical report export and 1-tap caregiver sharing feature that compiles a formatted summary (clinical PDF or CSV spreadsheet) of your food logs, companion vitals, fluid intake, and medication checklist adherence (morning and evening routine completion summary) for a selected 14-day, 30-day, or custom date range up to 365 days (as well as 7-day or 14-day caregiver summaries). You may optionally protect exported reports entirely on-device with a password (AES-256 encrypted PDF or WinZip AES-256 encrypted CSV `.zip` archive); passwords are used ephemerally for that export and are never saved or transmitted. Appointment-prep questions for your doctor stay on your device, are included in backups, and appear in clinical reports you export. These reports are generated entirely on-device and saved directly to device storage or shared solely through your device's native system share sheet with healthcare providers or trusted caregivers of your choosing. DietGauge operates no cloud sync, intermediary transfer servers, or automated sharing mechanisms; you retain full control over when and with whom your reports are shared.

---

## Advertising & Tracking (100% Ad-Free)

The app is completely free, contains zero advertisements, and includes no third-party advertising SDKs, ad networks, or user tracking services. We do not use or collect Google Advertising IDs (AAID), device tracking identifiers, or developer-operated analytics. (Note: On-device Google ML Kit libraries may collect standard diagnostic and API performance metrics as documented by Google Play Services). DietGauge qualifies for European Union Digital Services Act (EU DSA) **Non-Trader** status.

---

## Health & Medical Boundaries (Not Medical Advice)

DietGauge is a passive tracking and awareness tool designed in accordance with FDA General Wellness guidance. It is not a medical device (Software as a Medical Device - SaMD) and does not diagnose, treat, cure, mitigate, prevent, or provide clinical management for hypertension, cardiovascular disease, kidney disease, or any other medical condition. Always follow the personalized guidance of your physician, cardiologist, or registered dietitian regarding your diet, nutrient limits, and medical care.

---

## EEA & UK Privacy Rights (GDPR)

If you are located in the European Economic Area (EEA) or the United Kingdom, the General Data Protection Regulation (GDPR / UK GDPR) applies as follows:

- **Data Controller & Scope:** OrNexGen (`organizer.next.generation@gmail.com`) acts as data controller only for personal data we actually receive—support emails you send us and optional anonymous missing-food reports (with Supabase acting as our processor). Because DietGauge has no user accounts, we never collect, access, or store your on-device food logs, vitals, or health records.
- **Legal Bases for Processing:**
  - *Providing user-requested lookups (Art. 6(1)(b) / Art. 6(1)(f)):* When you run an online food search or scan a barcode, your device sends the search term or barcode directly over HTTPS to USDA FoodData Central and/or Open Food Facts to return nutrition results; those third-party services receive the query and your IP address and handle them under their own privacy policies (as disclosed under *Food Search and Barcode Lookup (USDA FoodData Central & Open Food Facts)* above). Bundled offline catalog lookups remain 100% on-device.
  - *Support inquiries (Art. 6(1)(f)):* If you contact us by email, we process your email address and message solely to reply and retain them only as long as reasonably necessary to resolve your request.
  - *Explicit opt-in integrations (Art. 6(1)(a) / Art. 9(2)(a)):* Optional Android Health Connect sync and voice input/dictation are disabled by default and initiated only by you. Health Connect sync operates strictly on-device, while voice input/dictation runs either on-device (via the optional **Offline Voice Pack**) or via Android's system speech recognizer (which may send audio to its provider under that provider's privacy policy); neither is sent to us. Insofar as GDPR applies, they rely on your explicit consent under Art. 6(1)(a) and, for Health Connect health data, Art. 9(2)(a) (via your explicit in-app consent and Android system permission grant).
  - *Optional anonymous missing-food reports (Art. 6(1)(a)):* Disabled by default and sent only when you explicitly opt in. Reports contain no account, device ID, or meal timestamps, are received by us via our processor Supabase solely to prioritize catalog additions, and are retained for at most **180 days** (deleted sooner once processed or discarded).
- **Your GDPR Rights (Access, Rectification, Erasure, Portability, Restriction, Objection, Withdrawal of Consent):**
  - *Withdrawal of consent (Art. 7(3)):* Where processing relies on consent, you may withdraw it at any time without affecting prior processing—disable anonymous missing-food reports in **Settings > Data & Sync > Catalog contributions > Report missing foods anonymously** (which immediately deletes unsent local reports), disable voice input in **Settings > Appearance & Display > Voice input & dictation**, remove the optional offline voice pack in **Settings > General > Offline Voice Pack** (or revoke Microphone permission in Android system settings: **Settings > Apps > DietGauge > Permissions > Microphone**), disable optional product photos (and clear the local cache) in **Settings > Nutrition > Food Display & Photos**, or revoke Health Connect permissions in Android system settings (**Settings > Security & privacy > Privacy > Health Connect > App permissions > DietGauge**).
  - *Anonymous missing-food reports (Art. 11):* Optional missing-food reports carry no account, name, email, or device identifier, so we cannot link a report to an individual to provide per-person access, rectification, or erasure; turning off **Report missing foods anonymously** (which deletes unsent local reports) and automatic server-side deletion after at most **180 days** are your controls.
  - *On-device records:* Because your health and nutrition data remains exclusively on your device, you exercise these rights directly—by viewing or editing logs in the app, exporting a portable (plain, compressed, or password-encrypted) backup, or clearing app data / uninstalling the app for permanent erasure.
  - *Support emails:* You may email `organizer.next.generation@gmail.com` at any time to request access to, correction of, or deletion of support correspondence you sent us.
  - *Complaints:* You have the right to lodge a complaint with your local EEA or UK data protection supervisory authority.
- **International Data Transfers:** User-initiated queries to USDA FoodData Central (United States), optional opted-in anonymous missing-food reports sent to Supabase, and platform services (such as Google ML Kit diagnostic metrics or your device's speech recognition provider) may involve processing outside the EEA/UK under those providers' respective privacy policies and safeguards.

---

## Children's Privacy

DietGauge is not directed to children under 13 (or the minimum digital-consent age required in your country), and we do not knowingly collect personal information from children.

---

## Changes to this Privacy Policy

If we update this privacy policy, the revised version will be published on this page with an updated "Last updated" date. You can review the authoritative live version at [https://ornexgen.github.io/dietgauge-privacy/](https://ornexgen.github.io/dietgauge-privacy/).

---

## Contact & Developer Information

If you have questions, feedback, or concerns regarding this privacy policy or DietGauge's data practices, please contact:

- **Developer:** OrNexGen (Publisher: `com.ornexgen.dietgauge`)
- **Email:** organizer.next.generation@gmail.com
- **Website & Privacy Policy:** [https://ornexgen.github.io/dietgauge-privacy/](https://ornexgen.github.io/dietgauge-privacy/)

<!-- PRIVACY_SYNC_WATERMARK
LAST_SYNCED_COMMIT: 5eba6f18cd57279b704f8ee2ade6d565b6dbe20f
LAST_SYNCED_DATE: 2026-12-31
LAST_SYNCED_ITEM: [FEAT-113]
LIVE_GHPAGES_SYNCED_DATE: 2026-12-28
-->
