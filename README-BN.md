# TetraPak Production Analytics

**Pran Dairy Ltd.** · **The Nar Technologies**

## GitHub থেকে APK তৈরি
1. ZIP Extract করে ভেতরের সব ফাইল ও ফোল্ডার Repository root-এ upload করুন।
2. GitHub → Actions → Build Android APK → Run workflow।
3. Build শেষ হলে `TetraPak-Production-Analytics-APK` artifact download করুন।

## Android icon resources
`android-res/src/main/res/`-এ Android launcher-এর density-wise `mipmap` PNG, adaptive icon XML, foreground icon এবং splash drawable রাখা হয়েছে। GitHub workflow এগুলো generated Android project-এর `android/app/src/main/res/`-এ copy করে।

মূল HTML `www/index.html`-এ অপরিবর্তিত রাখা হয়েছে। এই workflow debug APK তৈরি করে; production signing আলাদাভাবে configure করতে হবে।
