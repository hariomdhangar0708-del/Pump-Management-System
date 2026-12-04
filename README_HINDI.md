# Pump Ledger (Taheri Stores) — Windows .exe सेटअप गाइड

इस प्रोजेक्ट में आपकी `Petrol_Pump_Offline_System_v2 (1).html` फ़ाइल को **Tauri v2** के अंदर पैक कर दिया गया है और आपका GitHub यूज़रनेम (`hariomdhangar0708-del`) पहले से सेट कर दिया गया है।

## आसान स्टेप्स (GitHub Actions से .exe + Auto-Update)
1. **GitHub Repo बनाएं:** https://github.com/new पर जाकर **`pump-ledger`** नाम से एक नया Repository बनाएं।
2. **Tauri Key जनरेट करें:** अपने Windows PC पर इस अनज़िप किए गए फ़ोल्डर में Terminal खोलें और चलाएं:
   ```bash
   npx @tauri-apps/cli signer generate -w tauri.key
   ```
   एक आसान पासवर्ड डालें। स्क्रीन पर दिखने वाली **Public Key** कॉपी करें।
3. **Public Key पेस्ट करें:** `src-tauri/tauri.conf.json` को Notepad में खोलकर `REPLACE_WITH_YOUR_TAURI_PUBLIC_KEY` की जगह वह Public Key पेस्ट करें और Save करें। (आपका GitHub लिंक पहले से सेट है।)
4. **GitHub Secrets जोड़ें:** अपने `pump-ledger` रेपो की **Settings -> Secrets and variables -> Actions** में 2 Secrets जोड़ें:
   - `TAURI_SIGNING_PRIVATE_KEY`: `tauri.key` फ़ाइल को Notepad में खोलकर उसका पूरा टेक्स्ट पेस्ट करें।
   - `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`: स्टेप 2 में डाला गया पासवर्ड।
5. **कोड अपलोड करें और Release चलाएं:** इस पूरे फ़ोल्डर को GitHub रेपो में पुश करें और `v2.0.0` टैग पुश करें:
   ```bash
   git init
   git add .
   git commit -m "Initial Pump Ledger Desktop"
   git branch -M main
   git remote add origin https://github.com/hariomdhangar0708-del/pump-ledger.git
   git push -u origin main
   git tag v2.0.0
   git push origin v2.0.0
   ```
   बस 4–5 मिनट में GitHub के **Releases** पेज पर आपका डबल-क्लिक `.exe` इंस्टॉलर और `latest.json` (ऑटो-अपडेट के लिए) तैयार हो जाएगा!
