# মালাই এন্ড মোর — ওয়েবসাইট ও Android পাবলিশ গাইড

Monsur, দুটো পথই তৈরি: প্রথমে ওয়েবসাইট (টেবিলে QR কোডের জন্য সবচেয়ে কাজের), তারপর Android অ্যাপ। আগের অ্যাপগুলোর মতোই ধাপে ধাপে করো।

> **গুরুত্বপূর্ণ সতর্কতা:** অ্যাডমিন প্যানেলে (PIN দিয়ে) দাম/অফার/আইটেম বদলালে সেটা **শুধু ওই ফোনেই সেভ থাকে, কোনো সার্ভারে যায় না** — তাই সব কাস্টমারের কাছে নিজে থেকে পৌঁছাবে না। স্থায়ীভাবে সবার জন্য বদলাতে হলে অ্যাডমিন থেকে "মেনু সেভ করুন" ফাইলটা তোমাকে পাঠাতে হবে, তুমি নতুন করে বানিয়ে আবার আপলোড করবে। ভবিষ্যতে সার্ভারসহ সংস্করণ করলে এই সমস্যা থাকবে না।

---

## ভাগ 1: ওয়েবসাইট (Vercel Drop)

1. মোবাইলের ব্রাউজারে যাও: https://vercel.com/drop
2. `malai-and-more-website.zip` ফাইলটি বেছে দাও (ZIP-টাই দেবে, unzip লাগবে না)।
3. Deploy চাপ দাও, লিংক পেলে খুলে মেনু/ছবি/WhatsApp অর্ডার পরীক্ষা করো।
4. **Claim Project:** লিংক স্থায়ী রাখতে নিজের Gmail দিয়ে Claim করে নিজের অ্যাকাউন্টে নাও, নাহলে লিংক অস্থায়ী থেকে যেতে পারে। পাসওয়ার্ড/OTP কাউকে দিও না।
5. লাইভ লিংক দিয়ে QR কোড বানিয়ে 3টা টেবিলে লাগিয়ে দাও — কাস্টমার স্ক্যান করে টেবিল নম্বর বেছে অর্ডার WhatsApp-এ পাঠাবে।

---

## ভাগ 2: Android অ্যাপ (GitHub → APK → APKPure)

### 1. GitHub repository
নাম:
```
malai-and-more-app
```
Description:
```
Malai and More - Bengali cafe menu and table order app. Order goes to WhatsApp. Fazilpur Bazar, Feni.
```
Public রেখে Create করো। খালি repository হলে upload হবে না — প্রথমে README.md তৈরি করো: repository পেজে "creating a new file" / Add file → Create new file, নাম দাও `README.md`, ভেতরে শিরোনাম লিখে Commit changes চাপ দাও (popup এলে আবার সবুজ Commit changes)। "Remove README.md file" popup এলে Cancel চাপ দেবে, README মুছবে না।

### 2. ZIP ডাউনলোড ও unzip
`malai-and-more-android.zip` ডাউনলোড করে unzip করো। ZIP-টা নিজে upload করবে না, ভেতরের ফাইলগুলো upload করবে।

### 3. ফাইল upload (প্রতিটা ফোল্ডার আলাদা লিংকে)
- মূল ফাইল (package.json, package-lock.json, capacitor.config.json, privacy.html, README-BN.md): https://github.com/monsuralamsamim/malai-and-more-app/upload/main
- www/index.html: https://github.com/monsuralamsamim/malai-and-more-app/upload/main/www
- www/assets-এর সব ছবি: https://github.com/monsuralamsamim/malai-and-more-app/upload/main/www/assets
- resources/icon.png: https://github.com/monsuralamsamim/malai-and-more-app/upload/main/resources

প্রতিবার Commit changes চাপ দাও। ফোনের upload-এ ফোল্ডার ভেঙে যায়, তাই প্রতিটা ফোল্ডারের ফাইল তার নিজের লিংকেই দেবে।

### 4. Secret বসাও (নতুন আলাদা পাসওয়ার্ড, খাতায় লিখে রাখো, কাউকে পাঠিও না)
https://github.com/monsuralamsamim/malai-and-more-app/settings/secrets/actions
```
KEYSTORE_PASSWORD
```
মান: তোমার নতুন আলাদা পাসওয়ার্ড (আগের অ্যাপের পাসওয়ার্ড ব্যবহার করবে না)
```
KEY_ALIAS
```
মান:
```
malai-and-more
```
```
KEY_PASSWORD
```
মান: একই নতুন পাসওয়ার্ড আবার

পাসওয়ার্ড কারো সঙ্গে শেয়ার করবে না, স্ক্রিনশটও পাঠাবে না।

### 5. build ফাইল সবার শেষে
Downloads থেকে পুরোনো build-apk.yml থাকলে মুছে, নতুনটা ডাউনলোড করে upload করো:
https://github.com/monsuralamsamim/malai-and-more-app/upload/main/.github/workflows

### 6. APK ডাউনলোড ও পরীক্ষা
Actions-এ সবুজ টিক এলে দুটো ডাউনলোড করো:
- **malai-and-more-release-apk** — APKPure-এ জমা দেবে (ZIP Extract করে ভেতরের .apk)
- **keystore-backup-encrypted** — চাবির ব্যাকআপ, যত্নে রাখো, কাউকে পাঠিও না, APKPure-এ upload করবে না

আগে নিজের ফোনে release APK install করে পরীক্ষা করো: মেনু/ছবি আসে কিনা, টেবিল বেছে WhatsApp অর্ডার যায় কিনা, অ্যাডমিন PIN কাজ করে কিনা। debug APK (malai-and-more-apk) শুধু নিজের পরীক্ষার জন্য, APKPure-এ দেবে না।

### 7. Privacy Policy চালু
https://github.com/monsuralamsamim/malai-and-more-app/settings/pages
Branch: main, ফোল্ডার: / (root), Save। লিংক হবে:
```
https://monsuralamsamim.github.io/malai-and-more-app/privacy.html
```
লিংকটা খুলে দেখে নেবে যে পেজটা আসছে।

### 8. APKPure
Developer Console → ADD APPLICATION
Package Name:
```
com.monsuralamshamim.malaiandmore
```
App name:
```
মালাই এন্ড মোর
```
Type:
```
App
```
Category:
```
Food & Drink
```
Content Rating:
```
Everyone
```
আইকন: icon-512-alpha.png, Feature Graphic: feature-graphic-1024x500.png, স্ক্রিনশট: listing-screenshots-এর 5টা ছবি।

Privacy Policy URL:
```
https://monsuralamsamim.github.io/malai-and-more-app/privacy.html
```
Short Description:
```
Malai and More cafe menu - table order straight to WhatsApp
```
Description:
```
মালাই এন্ড মোর (Malai and More) - cafe menu and ordering app, Fazilpur Bazar (opposite Grameen Bank), Feni, Bangladesh.

• Full menu with photos and prices - rong cha, dudh cha, coffee, juice, mocktail, milkshake, lassi, waffle, snacks and more
• Choose Table 1, 2, 3 or Parcel, add items, see the total
• Order goes straight to the shop on WhatsApp: 01632-561246
• Discount prices and special offer banner
• Call, WhatsApp and Facebook buttons
• Free, no ads, no account

App Creator: Monsur Alam Samim
```
What's new:
```
First release - full menu with photos and prices, table/parcel choice, WhatsApp ordering, discount and offer banner.
```
সব বসিয়ে, Extract করা release .apk upload করে Publish করো। অনুমোদনে কয়েক দিন লাগতে পারে, অনুমোদনের আগে public পেজ live হবে না।
