# Privacy Policy — WIFI Selector

**Last updated:** December 19, 2026  
**Package Name:** `com.wifiselector.app`

WIFI Selector ("the App") is committed to protecting your privacy. This Privacy Policy explains how the App handles information on your device.

---

## 1. Data Collection and Storage
**We do not collect, store, transmit, or sell any personal data.**

- **100% Local Storage:** All Wi-Fi network names (SSIDs), saved passwords (for QR sharing or quick connection), pinned slots, custom tile colors, display names, and app preferences are stored **exclusively on your device**.
- **Encryption:** Sensitive credentials stored by the App are protected locally using Android's `EncryptedSharedPreferences` backed by the Android Keystore.
- **No Cloud Backups or External Servers:** The App has `allowBackup` disabled and does not communicate with any external servers, analytics platforms, crash-reporting services, or advertising networks.

---

## 2. Permissions Explained

### Location & Nearby Wi-Fi Devices
(`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `NEARBY_WIFI_DEVICES`)
- **Why it is needed:** On Android, scanning nearby Wi-Fi networks and reading the active network's SSID and signal strength requires Location / Nearby Wi-Fi permissions.
- **How it is used:** Used solely in real time on your device to display available networks, show signal quality, and highlight the recommended network.
- **What we do NOT do:** Your physical location is never tracked, logged, stored, or shared with anyone.

### Background Location
(`ACCESS_BACKGROUND_LOCATION`)
- **Why it is needed:** Optional permission used only if you enable the **Home Screen Widget** background monitor so the widget can automatically refresh Wi-Fi status and signal strength even when the main app is closed.
- **How it is used:** Runs locally on your device only while background monitoring is enabled. You can disable it at any time in the App's Settings or in Android System Settings.

### Foreground Service & Notifications
(`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`)
- Used only when background widget monitoring is active, to keep the Home Screen Widget responsive and comply with Android's foreground service notification requirement.

---

## 3. Wi-Fi QR Code Sharing
When you choose to generate a QR code for a Wi-Fi network, the QR code is created locally on your device and displayed on your screen. No network details leave your device unless you intentionally share them.

---

## 4. Third-Party Services & Ads
WIFI Selector contains **no ads**, **no tracking SDKs**, and **no third-party analytics**.

---

## 5. Children's Privacy
The App does not knowingly collect any personal information from anyone, including children under the age of 13.

---

## 6. Changes to This Privacy Policy
If we update this Privacy Policy, the new version will be posted on this page with an updated "Last updated" date.

---

## 7. Contact Us
If you have any questions about this Privacy Policy, please contact:  
**Email:** `[REPLACE_WITH_YOUR_SUPPORT_EMAIL]`

---
---

# מדיניות פרטיות — WIFI Selector

**עדכון אחרון:** 19 בדצמבר 2026  
**שם חבילה:** `com.wifiselector.app`

אפליקציית **WIFI Selector** ("האפליקציה") מחויבת להגנה על פרטיותך. מסמך זה מסביר כיצד האפליקציה מטפלת במידע במכשירך.

## 1. איסוף ושמירת מידע
**איננו אוספים, שומרים, משדרים או מוכרים מידע אישי כלשהו.**
- **שמירה מקומית בלבד:** שמות רשתות ה־Wi-Fi, סיסמאות שמורות (לשיתוף QR או חיבור מהיר), העדפות אריחים, צבעים ושמות מותאמים נשמרים **אך ורק על גבי המכשיר שלך**.
- **הצפנה:** נתונים רגישים נשמרים מקומית באמצעות מנגנון ההצפנה של אנדרואיד (`EncryptedSharedPreferences` ו־Android Keystore).
- **ללא שרתים חיצוניים:** האפליקציה אינה מתקשרת עם שרתים חיצוניים, אינה כוללת כלי אנליטיקה, ואינה מגבה מידע לענן (`allowBackup="false"`).

## 2. הסבר על ההרשאות
- **מיקום ומכשירי Wi-Fi קרובים:** נדרש על ידי מערכת אנדרואיד אך ורק לצורך סריקת רשתות Wi-Fi זמינות, זיהוי הרשת המחוברת ומדידת עוצמת האות. המיקום הפיזי שלך אינו נשמר ואינו משותף לעולם.
- **מיקום ברקע (אופציונלי):** משמש אך ורק אם הפעלת את ניטור הרקע עבור **ווידג׳ט מסך הבית**, כדי שיוכל להתעדכן אוטומטית גם כשהאפליקציה סגורה. ניתן לכבות זאת בכל עת בהגדרות האפליקציה או בהגדרות המכשיר.
- **שירות רקע והתראות:** משמשים אך ורק להפעלת עדכוני הווידג׳ט בהתאם לדרישות מערכת אנדרואיד.

## 3. פרסומות וצד שלישי
האפליקציה **ללא פרסומות** וללא רכיבי מעקב של צד שלישי.

## 4. יצירת קשר
לשאלות בנוגע למדיניות פרטיות זו, ניתן לפנות לכתובת:  
**דוא״ל:** `[REPLACE_WITH_YOUR_SUPPORT_EMAIL]`
