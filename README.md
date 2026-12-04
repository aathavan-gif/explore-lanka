# Explore Lanka 🇱🇰

Sri Lanka சுற்றுலா இடங்கள் app (Tamil / English / Sinhala). Website + Android APK இரண்டும் GitHub-லேயே தானாக build ஆகும்.

## GitHub-ல் இயக்குவது (laptop-ல் எதுவும் install செய்ய வேண்டாம்)

1. github.com-ல் புதிய repository உருவாக்கவும் (எ.கா. `explore-lanka`, Public).
2. இந்த folder-ன் எல்லா file-களையும் (`.github` folder உட்பட) upload செய்யவும்.
   Branch பெயர் `main` ஆக இருக்க வேண்டும்.
3. **Website:** Settings → Pages → Source: **GitHub Actions** என்று தேர்வு செய்யவும்.
   சில நிமிடங்களில் `https://<உங்கள்-username>.github.io/explore-lanka/` திறக்கும்.
4. **APK:** Actions tab → **Build Android APK** → முடிந்ததும் கீழே *Artifacts* → `explore-lanka-apk` பதிவிறக்கவும்.
   Zip-ஐ திறந்து `app-debug.apk`-ஐ phone-ல் install செய்யவும் ("Unknown sources" அனுமதி தேவை).
5. Code மாற்ற: `www/index.html` edit செய்து commit செய்தால் இரண்டும் மீண்டும் build ஆகும்.

## கவனிக்க
- GitHub / APK பதிப்பில் Claude cloud database இல்லை. Admin panel திறக்காது; reviews / புதிய இடங்கள் phone-க்குள் மட்டும் (நினைவகத்தில்) இருக்கும்.
- எல்லோருக்கும் பகிர Firebase அல்லது Supabase இணைக்க வேண்டும்.
- இந்த APK debug பதிப்பு. Play Store-க்கு signed AAB தேவை (Google Play Console கணக்கு ~$25).
- GPS coordinates தோராயமானவை.
