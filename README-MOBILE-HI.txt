मोबाइल से APK बनाने का तरीका

1. GitHub पर अपना अकाउंट बनाएं/लॉगिन करें: https://github.com
2. + दबाकर New repository चुनें। नाम OperationChittanpura रखें। Private चुनें और Create repository दबाएं।
3. Add file > Upload files चुनें। इस ZIP को फोन में Extract करें और ZIP के अंदर की सभी फाइलें/फोल्डर (app, .github, build.gradle, settings.gradle, gradle.properties आदि) repository में अपलोड करें। ध्यान दें: .github फोल्डर भी जरूर अपलोड हो।
4. Commit changes दबाएं।
5. Repository के Actions टैब में जाएं। "Build Operation Chittanpura APK" workflow खोलें। जरूरत हो तो Run workflow दबाएं।
6. Build पूरा होने पर workflow run खोलें। नीचे Artifacts में Operation-Chittanpura-debug-APK डाउनलोड करें। ZIP खोलकर APK इंस्टॉल करें।

ध्यान दें:
- यह debug APK है, Play Store release नहीं।
- GitHub Actions build क्लाउड पर करेगा, फोन में Android Studio/Gradle की जरूरत नहीं।
- Repository Private रखें; Public करने पर प्रोजेक्ट का source code सबको दिख सकता है।
- APK इंस्टॉल करते समय Android अज्ञात स्रोत से इंस्टॉल की अनुमति मांग सकता है। केवल अपने बनाए प्रोजेक्ट की APK इंस्टॉल करें।
