# Didar Ahmad Portfolio — Liquid Glass + Admin

## এই প্যাকেজে যা আছে
- `index.html`: বাংলা/ইংরেজি পাবলিক পোর্টফোলিও, Liquid Glass UI, Light/Dark theme
- `admin.html`: Gmail/Password Admin Dashboard
- `firebase-config.js`: আপনার Portfolio Firebase Web App config বসানোর ফাইল
- `firestore.rules`: Public read + নির্দিষ্ট Admin UID ছাড়া write বন্ধ রাখার নিরাপত্তা নিয়ম

## গুরুত্বপূর্ণ সীমাবদ্ধতা/ডিজাইন সিদ্ধান্ত
- Firebase Spark plan-এ থাকার জন্য Firebase Storage ব্যবহার করা হয়নি।
- Admin থেকে ছবি আপলোড করলে ব্রাউজার ছবিকে WebP-তে ছোট করে Firestore-এর আলাদা image document-এ রাখে। প্রতিটি ছবি 400 KB-এর নিচে রাখতে হবে। বড় ছবি/ভিডিওর জন্য এই পদ্ধতি নয়।
- Firestore document size limit-এর নিচে রাখার জন্য ছবিগুলো আলাদা document-এ রাখা হয়। অনেক বড়/অনেক ছবি হলে ভবিষ্যতে dedicated image hosting দরকার হতে পারে।
- `firebase-config.js`-এর config public web config; এটি password নয়। কিন্তু Admin UID-কে Firestore Rules-এ বসানো জরুরি।
- কোনো Firebase Service Account key, private key বা GitHub token ওয়েবসাইটে রাখবেন না।

## সেটআপ (একবার)
1. ZIP extract করে `index.html`, `admin.html`, `firebase-config.js`, `firestore.rules` একই GitHub repository-র root-এ রাখুন।
2. Firebase Console-এ শুধু Portfolio project খুলুন; Smart Madrasa project নয়।
3. Project settings → General → Your apps → Web app → SDK setup and configuration → Config থেকে `apiKey`, `authDomain`, `projectId`, `appId` কপি করে `firebase-config.js`-এ বসান।
4. Authentication → Sign-in method → Email/Password চালু করুন।
5. Authentication → Users → Add user থেকে আপনার নিজের Admin Gmail ও শক্তিশালী Password দিয়ে একটিমাত্র account তৈরি করুন। Public sign-up এখানে নেই।
6. Authentication → Users থেকে ঐ account-এর UID কপি করুন।
7. Firestore Database → Rules-এ `firestore.rules`-এর সব নিয়ম paste করুন। `PASTE_ADMIN_AUTH_UID`-এর জায়গায় আপনার UID বসান। Publish করুন।
8. `firebase-config.js`-এ `PASTE_...` কোনো placeholder যেন না থাকে।
9. GitHub Pages-এ deploy হলে `/admin.html` খুলে লগইন করুন। পাবলিক ওয়েবসাইটে Admin button নেই।
10. Admin থেকে পরিবর্তন করে Save করুন; পাবলিক সাইট রিফ্রেশ করলে আপডেট দেখা যাবে।

## প্রথমবারের ডেটা
প্রথম লগইনের পর Admin Dashboard ডিফল্ট পোর্টফোলিও তথ্য দেখাবে। Save চাপলে Firestore-এ `portfolio/main` document তৈরি হবে।

## ছবি আপলোড
- Admin থেকে JPG/PNG নির্বাচন করুন।
- ব্রাউজার ছবিকে WebP-তে কমপ্রেস করে Firestore-এ সংরক্ষণ করে।
- প্রতি ছবির সর্বোচ্চ 400 KB।
- Firestore free quota ও document limit মাথায় রেখে অপ্রয়োজনীয় বড়/অনেক ছবি আপলোড করবেন না।

## নিরাপত্তা
- `firestore.rules`-এ সঠিক Admin UID না বসালে write কাজ করবে না।
- UID কারও সঙ্গে শেয়ার করবেন না।
- Firebase Authentication-এ অন্য কোনো user account তৈরি করবেন না।
- Firestore Rules-এ `allow read, write: if true` দেবেন না।
- GitHub Pages static hosting; `admin.html` লুকানো থাকলেও আসল নিরাপত্তা Firestore Rules ও Authentication দেয়।
