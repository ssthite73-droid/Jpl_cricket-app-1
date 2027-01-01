JPL SportBuzz – Firebase Cloud Sync Build

महत्त्वाचे:
1) index.html, manifest.json, sw.js, icon-192.png, icon-512.png या फाईल्स GitHub repository च्या ROOT मध्ये अपलोड करा.
2) Firebase Console > Firestore Database > Rules मध्ये firestore.rules मधील नियम तपासून Publish करा.
3) Authentication > Settings > Authorized domains मध्ये ssthite73-droid.github.io असावे.
4) Authentication > Sign-in method > Phone Enabled असावे.
5) Firestore database आधीपासून तयार असणे आवश्यक आहे.
6) Admin OTP नंबर +919595665527 आहे.
7) इतर सर्व वापरकर्ते सध्या read-only दर्शक आहेत. Scorer/Captain role assignment अजून या build मध्ये जोडलेले नाही.
8) Admin OTP login नंतर स्थानिक JPL डेटा पहिल्यांदा Firestore मध्ये जाईल. नंतरचे बदल सर्व devices वर sync होतील.
9) Phone OTP साठी Firebase Phone Authentication आणि reCAPTCHA योग्यरीत्या configure असणे आवश्यक आहे.
