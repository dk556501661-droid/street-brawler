STREET BRAWLER - ANDROID APK BUILD PROJECT

Yeh project HTML game prototype ko Android app (debug APK) mein pack karta hai.
APK GitHub Actions ke online runner par banega. Iske liye laptop ki zaroorat nahi honi chahiye.

A. ZIP ko taiyar karo
1. ZIP ko phone mein download karo.
2. File Manager mein ZIP par tap karke Extract karo.
3. Extract hue street_brawler_android folder ko kholo.
4. Is folder ke ANDAR ka saara content GitHub par upload karna hai.
   Sirf ZIP file upload mat karna. www folder aur .github/workflows folder bhi zaroori hain.

B. GitHub par upload
1. github.com par sign in karo.
2. New repository banao. Naam: street-brawler-android
3. Repository banate waqt README, .gitignore ya license ko auto-add mat karna (blank repo rakho).
4. Repository mein Add file > Upload files kholo.
5. Extracted folder ke andar ka saara content select karke upload karo.
6. Confirm karo ki upload ke baad repository mein www folder aur .github/workflows/build-apk.yml file dikh rahi hai.
7. Commit changes dabao.

Agar phone ke file picker mein .github folder nahi dikhta:
1. GitHub repository mein Add file > Create new file kholo.
2. Filename box mein yeh poora path likho:
   .github/workflows/build-apk.yml
3. ZIP ke GITHUB_WORKFLOW_COPY.txt mein diya gaya poora YAML code paste karo.
4. Commit changes dabao.

C. APK download
1. Repository ke Actions tab mein jao.
2. Build Street Brawler APK workflow/run kholo.
3. Build successful hone ka intezar karo (green tick).
4. Run page ke neeche Artifacts section mein street-brawler-debug-apk par tap karo.
5. Download hui artifact ZIP ko Extract karo.
6. Uske andar app-debug.apk milega. Use tap karke install karo.

ZAROORI BAATEIN
- Yeh debug/testing APK hai, Play Store release nahi.
- Build pehli baar kuch minute le sakta hai.
- GitHub Actions ki availability/limits account aur repository settings par depend karti hain.
- APK install karte waqt Android browser/file manager ke liye install permission maang sakta hai. Sirf apne isi project se bana APK install karo; install ke baad permission band kar do.
- GitHub password, OTP, recovery code ya private token kisi ko mat bhejna.
- Agar build fail ho, Actions page ka error screenshot bhejna. Password/secret wala hissa share mat karna.
